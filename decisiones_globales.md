# Decisiones globales

Aplican a todos los repos. Las decisiones propias de cada repo están en su
`docs/decisiones.md`.

| # | Decisión | Por qué | Fecha |
|---|---|---|---|
| G1 | **Orden de dominios:** bancos (hecho) → empresas → hogares → macro → LLM. Antes de empresas, las dimensiones comunes | Empresas se une con bancos por RUC y cantón; sus fuentes son CSV directos; hogares carga riesgo metodológico (factores de expansión, quiebres, ENEMDU 2026 atrasada) | 2026-11-02 |
| G2 | **Un repo por dominio y una sola base** para todos, con esquemas por capa y dominio (reemplaza a "una base por dominio") | Los cruces son un `JOIN` normal, sin FDW; un respaldo y un rol de lectura; el aislamiento lo dan los esquemas, los permisos y un registro de migraciones por repo | 2026-11-02 |
| G3 | **`ref` tiene un solo dueño, empresas-ecuador**; los demás lo leen en la misma base | Una sola definición de geografía, CIIU y fecha | 2026-11-02 |
| G4 | **Esquemas `meta_<dominio>` / `staging_<dominio>` / `<dominio>` + `ref` y `llm`**; tablas sin prefijo de dominio. Bancos conserva `meta`/`staging`/`marts` | Se lee como medallón (staging = silver, dominio = gold) y se porta a catálogos de forma mecánica | 2026-11-02 |
| G5 | **Código organizado por fuente** (`fuentes/<nombre>/` con el contrato `descubrir`/`descargar`/`parsear`) y `nucleo/` para lo común | Con 10 o más fuentes es más fácil de navegar que repartir el código por capa | 2026-11-02 |
| G6 | **SQL puro** para `staging → consumo` (sin dbt); DDL en migraciones `sql/NN` con la etapa `migrate` | Uniforme con bancos; una dependencia menos | 2026-11-02 |
| G7 | **No inferir atributos**: se toman de la fuente o no existen | Una marca deducida parece un dato y no lo es (en el SRI, 337 personas naturales de Galápagos tienen tercer dígito 9) | 2026-11-02 |
| G8 | **La calidad ERROR bloquea la publicación**; lo que no resuelve una llave va a cuarentena | Nunca NULL silencioso en consumo | 2026-11-02 |
| G9 | **LLM: agente con herramientas sobre métricas y vistas `llm.*`**, modelo local open source | Text-to-SQL a ciegas falla en joins, unidades y bases de precios (`dominios/llm.md`) | 2026-11-02 |
| G10 | **El volumen de crédito por actividad (Superbancos) va a benchmark-bancos** | Es dato del sistema financiero y usa el mismo scraper Share-one-Drive que CAPCOL | 2026-11-02 |
| G11 | **Medallón en una sola base; la capa de consumo se aísla con permisos (`marts_lectura`), no con otra base** | En Postgres no hay consultas entre bases: separar consumo obligaría a FDW o a copias y rompería la publicación atómica. Si hace falta aislar carga, se usa una réplica de lectura | 2026-11-02 |
| G12 | **Ninguna llave NULL en los hechos**: lo que no resuelve se nombra con un estado explícito en una dimensión (p. ej. `dim_ubicacion_reportada`); solo una medida que la fuente no publica puede quedar NULL | Un NULL no dice si el dato no existe, no se pudo resolver o se perdió; un estado sí | 2026-11-03 |
| G13 | **El IPC del INEC lo carga hogares-ecuador** (`hogares.fact_ipc_indice_mes`, base julio 2025 – junio 2026 = 100, detalle por producto × ciudad); los demás dominios lo leen y no cargan otro IPC. Los cuadros de salarios de la IEM del BCE (4.2.x) también son de hogares | Un solo deflactor para todo el ecosistema: dos copias del IPC, o una con otra base, rompen los cruces en términos reales | 2026-11-30 |
| G14 | **Dominio `banco_central` (repo `banco-central-ecuador`, esquemas `meta_banco_central`, `staging_banco_central`, `banco_central`)**: el BCE como agente (reservas, panoramas, oferta monetaria) y el país frente al resto del mundo (balanza de pagos, PII, deuda externa, inversión directa, tipo de cambio real, precios de comercio exterior). No carga lo que tiene dueño: tasas y sistema financiero → bancos; remesas parroquiales, IPC y salarios de la IEM → hogares (G13); cuentas nacionales, IMAEc y MIP → macro | modelar por agente económico y no catalogar como macro lo que publica el BCE sobre el país; el reparto evita cargar dos veces la misma serie | 2026-11-30 |
