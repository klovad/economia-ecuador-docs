# Dominio hogares y personas: traspaso

Levantamiento al **2026-11-02**, con URLs verificadas ese día (HTTP 200; se revisaron las
cabeceras reales de los CSV de BCE, MIES e IESS). Abreviaturas y convenciones como en
[`empresas.md`](empresas.md), sección "Convenciones de las tablas de fuentes".

## Fuentes

| Prio. | Fuente | URL | Contenido | Grano | Frec. / último dato | Autom. | DPA |
|---|---|---|---|---|---|---|---|
| P1 | **ENEMDU anual + pobreza por ingresos** (INEC) | `ecuadorencifras.gob.ec/enemdu-anual/` (`EMPLEO/2025/anual/2_BDD_DATOS_ABIERTOS_ENEMDU_2025_CSV.zip`); `/pobreza-por-ingresos/` (`POBREZA/2025/Diciembre/Bases_de_Datos_ENEMDU_diciembre_2025.zip`) | Ingreso per cápita, pobreza y extrema pobreza, Gini, NBI, empleo | Persona y hogar; provincia (anual) | Semestral; dic-2025 | D | Sí, CIIU 4 y CIUO |
| P1 | **Censo 2022**, microdatos | `/documentos/web-inec/bd-censo/cantonal/BDD_CPV2022_CANT_CSV.zip`, `.../manzana/BDD_CPV2022_MANLOC_CSV.zip`; REDATAM en redatam.inec.gob.ec | Vivienda, hogar y persona | Hasta sector censal | Única (próximo ~2032) | D (archivos muy grandes) | Sí |
| P1 | **Remesas** (BCE) | `contenido.bce.fin.ec/documentos/Estadisticas/SectorExterno/BalanzaPagos/Remesas/BDD_Remesas_de_trabajadores.csv` (+ `_entidad.csv`) | Monto USD y número de giros, país de origen, tipo de entidad | **Parroquia** × mes | Trimestral; jun-2026 | D (`\|`, coma decimal) | Códigos nativos |
| P1 | **Bonos y pensiones** (MIES/MTDH) | CKAN org `ministerio-de-inclusion-economica-y-social` (p. ej. `mtdh-datos-abiertos-tercer-trimestre-2026-bonos-y-pensiones`) | BDH, Mis Mejores Años, discapacidad; edad, sexo, etnia | Beneficiario anonimizado; parroquia | Mensual, publicado por trimestre; sep-2026 | CKAN | `idprov17/idcant17/idparr17` **sin ceros a la izquierda** |
| P1 | **Registro Social** | CKAN `urs_hogares_2026` (`hogares_rs18.csv`) | Vivienda, servicios, hogares, núcleos, personas | Parroquia | Anual o irregular | CKAN | Sí |
| P1 | **Canasta familiar básica + IPC** (INEC) | `/canasta-familiar-basica-de-consumo-cfbc/` (`Inflacion/canastas/2026/septiembre/Tabulados_CFBC_CSV.zip`); `/indice-de-precios-al-consumidor-ipc/` | Costo de la canasta básica y vital, cobertura, IPC por división | Nacional y ciudades | Mensual; sep-2026 | D (mes en minúscula) | Ciudad |
| P1 | Salario básico unificado (BCE, IEM cuadro 4.2.2; fuente: Ministerio de Trabajo) | `contenido.bce.fin.ec/documentos/PublicacionesNotas/Catalogo/IEMensual/m{NNNN}/IEM-422-e.xlsx` | SBU, décimo tercero y décimo cuarto | Nacional, mes | Mensual; oct-2026 | D (Excel de reporte; varias ediciones para la historia) | — |
| P1 | Proyecciones de población rev. 2025 (INEC) | `/proyecciones-poblacionales/` (`Tabulados_Estimacion_Proyeccion_v2.xlsx`) | Población por sexo, edad y área | Cantón | Esporádica | D (Excel) | Sí |
| P2 | ENEMDU mensual y trimestral | `.../EMPLEO/{AAAA}/{Mes}_{AAAA}/2_BDD_DATOS_ABIERTOS_ENEMDU_{AAAA}_{MM}_CSV.zip` | Mercado laboral | Persona | Mensual; **may-2026 (atrasada)** | D (mes en español) | Sí |
| P2 | ENIGHUR 2024-2025 | `.../Estadisticas_Sociales/enighur/2024-2025/DATOS_ABIERTOS_ENIGHUR_v1.zip` | Ingresos y gastos (CCIF); 41.184 viviendas | Hogar, persona, ítem | Cada ~10 años | D (carga única) | Sí |
| P2 | Afiliados activos IESS | CKAN `afiliados-activos-del-seguro-general-obligatorio-y-regimen-especial-voluntario` | Afiliados por sexo, edad y tipo | Nacional | Mensual; sep-2026 | CKAN (encabezado de 2 filas, formato cambia) | No |
| P2 | Nacidos vivos y defunciones (INEC) | `/nacidos-vivos-y-defunciones-fetales/`, `/defunciones-generales/` | Natalidad, mortalidad CIE-10 | Registro individual | Anual (6-10 meses de rezago) | D / CKAN | Parroquia |
| P3 | Recaudación de personas naturales (SRI) | `sri_recaudacion_{AAAA}.csv`: **ya lo carga empresas**, filtrar `tipo_contribuyente` | Impuesto a la renta de personas naturales | Cantón × mes | Mensual | — | Reusar `marts.fact_emp_recaudacion_mes` |
| P3 | SRI Saiku ⚠️ | `srienlinea.sri.gob.ec/saiku-ui/` | Declaraciones IR de personas naturales | Cubo | Anual | JS | Nombres |
| P3 | ENSANUT 2018, ECV 2014, mapas de pobreza | INEC | Salud, nutrición, pobreza por consumo | Persona / cantón | Irregular | D | Sí |
| ✗ | SUT (MDT), central de riesgos de personas | — | Sin datos abiertos | — | — | — | — |

## Orden recomendado

1. Proyecciones de población (denominador de todo lo per cápita).
2. ENEMDU anual (dic) + pobreza 2007–2025.
3. Remesas.
4. MIES + Registro Social.
5. Canasta, IPC y SBU.
6. Censo 2022 cantonal.
7. Después: ENEMDU mensual, ENIGHUR e IESS.

## Modelo sugerido

Esquema de consumo `hogares` (internos `meta_hogares` y `staging_hogares`).

| Tabla | Grano |
|---|---|
| `fact_poblacion_anual` | cantón × año × sexo × grupo de edad × área |
| `fact_enemdu_persona` | persona × periodo (con `fexp`, `version_fexp`) — microdato |
| `fact_indicador_laboral_periodo` | periodo × dominio geográfico × indicador (agregado ya expandido) |
| `fact_pobreza_periodo` | periodo × dominio × indicador (pobreza, extrema, Gini) |
| `fact_remesas_trimestre` | parroquia × trimestre × país de origen |
| `fact_transferencia_mes` | parroquia × mes × tipo de bono |
| `fact_canasta_mes` | ciudad × mes |

Guardar el microdato **y** el agregado oficial. El LLM debe responder con el agregado
oficial, no recalcular expansiones.

## Trampas conocidas

1. **ENEMDU 2026 atrasada:** las rutas de junio a septiembre devuelven 404. Según
   Primicias, INEC publicará junio–octubre en diciembre de 2026. El pipeline debe tolerar
   meses faltantes y recargas retroactivas.
2. **Quiebre de sep-2020 a may-2021** (encuesta telefónica y cambio de ponderadores):
   usar `flag_quiebre`.
3. **Re-expansión al Censo 2022:** versionar con `version_fexp` y no mezclar
   generaciones de factores de expansión.
4. **DPA:** las parroquias cambiaron entre 2010 y 2022. Las correspondencias van en `ref`
   (pedirlas en empresas-ecuador).
5. **Formatos:** separadores `|` y `;`, coma decimal, latin-1 o UTF-8 con BOM.

## Hallazgos del perfil (2026-11-30)

El detalle está en `../hogares-ecuador/docs/fuentes/`. Corrigen lo levantado el 2026-11-02:

- **Remesas:** el grano es **mensual** (se publica cada trimestre) y el archivo solo trae desde 2025-01. Las parroquias urbanas vienen separadas.
- **MIES/MTDH:** no trae identificador ni **monto**; hay que agregarlo al cargar. El prefijo del archivo y el slug del paquete cambian con el nombre del ministerio, así que se descubren por la API de CKAN.
- **Registro Social:** `hogares_rs18.csv` es un **cubo agregado por parroquia** (2,8 M celdas), no un microdato. Las parroquias urbanas vienen agregadas en la cabecera.
- **Canasta:** la CFBC 2026 reemplaza a la CFB de 1982 y la serie no es comparable desde julio de 2026. El CSV es un reporte, con punto decimal.
- **Proyecciones:** la ruta vigente es "revision_2024_areas" y la hoja 3.4 trae cantón × edad × área × sexo, 2010–2035, al 30 de junio.
- **IPC:** desde julio de 2026 la base es **julio 2025 – junio 2026 = 100** (CCIF 2018) y la historia viene empalmada. Las páginas `/indice-de-precios-al-consumidor-{AAAA}/` traen enlaces directos: ponderaciones e índices por **producto × ciudad** (348 productos, 12 dominios; los índices por producto existen solo desde jul-2026), una serie empalmada hasta clase desde 2005, el índice general desde 1969 y los coeficientes de empalme. Los precios por establecimiento no son públicos. El dueño (hogares o macro) está por decidir.
- **SBU:** fuente estatal, **BCE IEM cuadro 4.2.2** (fuente declarada: Ministerio de Trabajo; las notas al pie citan el Registro Oficial). La serie mensual 2002–2026 se arma con varias ediciones (`IEM/m{NNNN}/IEM-422-e.xlsx`), coincide donde las ediciones se superponen y no tiene huecos. Va en un hecho, `fact_salario_mes`, no en una dimensión. 2002–2006 están "en proceso de unificación". No se usa prensa.
- **Censo 2022 cantonal:** la base de personas pesa 4,3 GB y la geografía llega hasta cantón. Se propone cargar agregados.
- **Pedidos a `ref`:** las parroquias `140157`, `170202`, `170203`, `011551` y `230200`, y una `ref.dim_pais` compartida con macro. (Estado actualizado en el hito de abajo.)

## Hito: fase 1 implementada (2026-11-30)

Modelo aprobado con D1–D5 y cargado en `hogares` (`../hogares-ecuador/docs/fuentes_datos.md`). El detalle vigente vive en el repo. Lo que afecta a otros repos:

- **Pedidos a empresas-ecuador (`ref`):**
  - ~~correspondencias de 8 códigos de parroquia~~ **atendido (2026-12-05):** `ref.correspondencia_dpa` (E13) resuelve 5; hogares las usa desde `sql/11`. `100300`, `130400` y `230200` (ENEMDU) no son parroquias en ningún clasificador del INEC y siguen sin equivalente;
  - ~~`ref.dim_pais` + `ref.alias_pais`~~ **atendido:** las remesas se enlazan por código ISO numérico (`hogares.dim_pais_reportado`, `vw_remesas_pais_mes`). `736` SUDÁN resuelve por `ref.alias_codigo_pais`; `689` KOSOVO queda `PAIS_SIN_CODIGO_ISO` (sin código ISO, fuera de `ref`);
  - ~~`ref.dim_fecha` desde 1969~~ **atendido:** empieza en 1927. El IPC general desde 1969 ya está en `hogares.fact_ipc_indice_mes` (2026-12-16); la canasta 1982–1999 sigue en staging.
- **Para leer desde otros dominios:**
  - deflactor: `hogares.fact_ipc_indice_mes` (G13; índice general nacional desde 1969, `serie = 'GENERAL_HISTORICA'`);
  - denominador per cápita: `hogares.vw_poblacion_canton_anio`;
  - cruces por cantón: `hogares.vw_remesas_canton_mes` y `hogares.vw_transferencias_canton_mes`;
  - indicadores de pobreza y empleo: `hogares.vw_indicador_vigente`.

