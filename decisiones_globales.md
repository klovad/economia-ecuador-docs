# Decisiones globales

Aplican a todos los repos. Las decisiones propias de cada repo están en su
`docs/decisiones.md`.

| # | Decisión | Por qué | Fecha |
|---|---|---|---|
| G1 | **Orden de dominios:** bancos (hecho) → empresas → hogares → macro → LLM (macro y LLM: ver G16 y G17). Antes de empresas, las dimensiones comunes | Empresas se une con bancos por RUC y cantón; sus fuentes son CSV directos; hogares carga riesgo metodológico (factores de expansión, quiebres, ENEMDU 2026 atrasada) | 2026-11-02 |
| G2 | **Un repo por dominio y una sola base** para todos, con esquemas por capa y dominio (reemplaza a "una base por dominio") | Los cruces son un `JOIN` normal, sin FDW; un respaldo y un rol de lectura; el aislamiento lo dan los esquemas, los permisos y un registro de migraciones por repo | 2026-11-02 |
| G3 | **`ref` tiene un solo dueño, empresas-ecuador** (pasa a un repo propio: G19); los demás lo leen en la misma base | Una sola definición de geografía, CIIU y fecha | 2026-11-02 |
| G4 | **Esquemas `meta_<dominio>` / `staging_<dominio>` / `<dominio>` + `ref`** (el esquema `llm` previsto no se crea: G16); tablas sin prefijo de dominio. Bancos conserva `meta`/`staging`/`marts` | Se lee como medallón (staging = silver, dominio = gold) y se porta a catálogos de forma mecánica | 2026-11-02 |
| G5 | **Código organizado por fuente** (`fuentes/<nombre>/` con el contrato `descubrir`/`descargar`/`parsear`) y `nucleo/` para lo común | Con 10 o más fuentes es más fácil de navegar que repartir el código por capa | 2026-11-02 |
| G6 | **SQL puro** para `staging → consumo` (sin dbt); DDL en migraciones `sql/NN` con la etapa `migrate` | Uniforme con bancos; una dependencia menos | 2026-11-02 |
| G7 | **No inferir atributos**: se toman de la fuente o no existen | Una marca deducida parece un dato y no lo es (en el SRI, 337 personas naturales de Galápagos tienen tercer dígito 9) | 2026-11-02 |
| G8 | **La calidad ERROR bloquea la publicación**; lo que no resuelve una llave va a cuarentena | Nunca NULL silencioso en consumo | 2026-11-02 |
| G9 | **LLM: agente con herramientas sobre métricas y vistas de cada dominio** (antes, vistas `llm.*`: ver G16), modelo local open source | Text-to-SQL a ciegas falla en joins, unidades y bases de precios (`dominios/asistente.md`) | 2026-11-02 |
| G10 | **El volumen de crédito por actividad (Superbancos) va a benchmark-bancos** | Es dato del sistema financiero y usa el mismo scraper Share-one-Drive que CAPCOL | 2026-11-02 |
| G11 | **Medallón en una sola base; la capa de consumo se aísla con permisos (`marts_lectura`), no con otra base** | En Postgres no hay consultas entre bases: separar consumo obligaría a FDW o a copias y rompería la publicación atómica. Si hace falta aislar carga, se usa una réplica de lectura | 2026-11-02 |
| G12 | **Ninguna llave NULL en los hechos**: lo que no resuelve se nombra con un estado explícito en una dimensión (p. ej. `dim_ubicacion_reportada`); solo una medida que la fuente no publica puede quedar NULL | Un NULL no dice si el dato no existe, no se pudo resolver o se perdió; un estado sí | 2026-11-03 |
| G13 | **El IPC del INEC lo carga hogares-ecuador** (`hogares.fact_ipc_indice_mes`, base julio 2025 – junio 2026 = 100, detalle por producto × ciudad); los demás dominios lo leen y no cargan otro IPC. Los cuadros de salarios de la IEM del BCE (4.2.x) también son de hogares | Un solo deflactor para todo el ecosistema: dos copias del IPC, o una con otra base, rompen los cruces en términos reales | 2026-11-30 |
| G14 | **Dominio `banco_central` (repo `banco-central-ecuador`, esquemas `meta_banco_central`, `staging_banco_central`, `banco_central`)**: el BCE como agente (reservas, panoramas, oferta monetaria) y el país frente al resto del mundo (balanza de pagos, PII, deuda externa, inversión directa, tipo de cambio real, precios de comercio exterior). No carga lo que tiene dueño: tasas y sistema financiero → bancos; remesas parroquiales, IPC y salarios de la IEM → hogares (G13); cuentas nacionales, IMAEc y MIP → produccion (G17) | Modelar por agente económico y no catalogar como macro lo que publica el BCE sobre el país; el reparto evita cargar dos veces la misma serie | 2026-11-30 |
| G15 | **Dominio `pagos` (repo `pagos-ecuador`, esquemas `meta_pagos`, `staging_pagos`, `pagos`)**: sistemas de pago que liquida el BCE (SPI, SCI, cámaras de compensación, SPL, recaudación) y pago directo (ACH-TETR de Banred). Solo datos públicos: lo más fino es día × cuenta de la entidad en el BCE, nunca personas. No carga lo que tiene dueño: reservas y panoramas → banco_central; sistema financiero por entidad → bancos; PIB → produccion (G17) | Repo aparte de banco-central-ecuador. Los sistemas de pago describen la infraestructura que usa el sistema financiero, con otra fuente (Síntesis) y otro ritmo de carga | 2026-12-16 |
| G16 | **No hay esquema `llm`.** Las vistas de consulta viven en el esquema de su dominio (`<dominio>.vw_*`): un grano por vista, unidad en el nombre y variaciones calculadas en la vista. El futuro asistente lee esas vistas con un rol propio de solo lectura, con permiso vista por vista y `statement_timeout`; no recibe datos personales (representantes legales) ni microdatos de encuestas | Cada cosa va en su dominio. Un esquema aparte duplicaría las vistas y separaría el dato de su dueño. La protección la da el permiso, no el esquema | 2026-12-24 |
| G17 | **El dominio `macro` se reemplaza por dos: `produccion`** (cuentas nacionales, IMAEc, matriz insumo-producto, VAB cantonal y petróleo) **y `gobierno`** (ingresos, gasto, presupuesto y deuda del sector público según el MEF). Ninguno existe todavía | "Macro" no dice qué contiene. `gobierno` es otro agente económico, y `produccion` es la medida del país que cruza a todos | 2026-12-24 |
| G18 | **Una tabla va en `ref` solo si la usan dos o más dominios**; si la usa uno, vive en su esquema. Por esta regla salen `puente_rama_bce_ciiu` (→ `banco_central`) y `dim_industria_cn` y `puente_ciiu_cicn`, hoy vacías (→ `produccion`). Las dimensiones de valor reportado (`dim_ubicacion_reportada`, `dim_pais_reportado`) se quedan en cada dominio | `ref` estaba guardando tablas de un solo consumidor. Lo reportado conserva el literal de cada fuente, así que no es común | 2026-12-24 |
| G19 | **`ref` pasa a un repo propio, `ref-ecuador`**, dueño único del esquema `ref`, sus semillas y sus alias. **Mientras no exista, el dueño sigue siendo empresas-ecuador (G3)** | Cuatro dominios dependen de `ref`; pedirle cada cambio al repo de empresas mezcla dos responsabilidades | 2026-12-24 |
| G20 | **Bancos usará `ref`** para fecha, cantón y provincia en lugar de sus copias, y al final `meta`/`staging`/`marts` pasarán a `meta_bancos`/`staging_bancos`/`bancos`, con vistas temporales que mantengan los nombres viejos (reemplaza la excepción de G4) | Es el único dominio sin llaves hacia `ref`. Va al final porque está en producción y lo leen benchmark-analisis y Power BI | 2026-12-24 |
| G21 | **El código común está en el paquete [`nucleo-ecuador`](https://github.com/klovad/nucleo-ecuador)**, con versión fija en cada repo, en lugar de copiarse. Lo usan Banco Central, hogares y pagos; falta empresas. Bancos conserva el suyo | Había cuatro copias y algunas ya diferían: una corrección no llegaba a las demás. La versión fija evita que un cambio del paquete rompa un repo sin que nadie lo decida | 2026-12-24 |

## Plan de aplicación de G16–G21

Una decisión de esta lista no cambia nada en la base hasta que su
paso esté hecho.

- [x] 1. Registrar las decisiones y actualizar esta documentación (2026-12-24).
- [ ] 2. Publicar los repositorios en GitHub. Hecho para la documentación, Banco Central,
  hogares y pagos (2026-12-24); falta empresas-ecuador, que tiene cambios sin commitear.
- [ ] 3. Crear `ref-ecuador` y mover las tres tablas de un solo consumidor (G18, G19).
- [ ] 4. Paquete común (G21) y CI. Hecho para Banco Central, hogares y pagos (2026-12-25);
  falta empresas.
- [ ] 5. Conectar bancos a `ref` y después renombrar sus esquemas (G20).
- [ ] 6. Crear `produccion` y después `gobierno` (G17).
