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
| P1 | Salario básico unificado | Acuerdo MDT-2025-195: USD 482 (2026), 470 (2025) | SBU | Nacional | Anual | Semilla manual | — |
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
