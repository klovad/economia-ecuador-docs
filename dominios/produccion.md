# Dominio producción: traspaso

**Planificado.** Junto con [gobierno](gobierno.md) reemplaza al antiguo dominio `macro`
(G17). Mide lo que produce el país: cuentas nacionales, actividad mensual, relaciones
entre industrias, valor agregado por cantón y petróleo. Es el dueño del PIB: los demás
dominios lo leen de aquí para sus razones sobre el PIB.

Levantamiento al **2026-11-02**. El portal del BCE migró a `contenido.bce.fin.ec`; las
URLs antiguas `.../home1/estadisticas/...jsp` dan 404. Las páginas internas cargan los
archivos por JavaScript: hay que descubrir los enlaces con Playwright y luego descargarlos
directamente. ⚠️ = no confirmado.

## Fuentes

| Prio. | Fuente | URL | Contenido | Frec. | Autom. |
|---|---|---|---|---|---|
| P1 | **CN Trimestrales** (BCE; año de referencia 2018, SCN2008) | `contenido.bce.fin.ec/cuentas-nacionales-trimestrales/` | PIB por oferta y demanda, VAB por industria, corrientes y constantes | Trimestral (~t+80 días) | JS → D |
| P1 | **IMAEc** (sucesor del IDEAC) | `contenido.bce.fin.ec/imaec/` → `/imaec-cuadros-de-resultados/` | Actividad mensual por sectores (mayo-2026: +1,6% interanual) | Mensual (~t+50) | JS → D |
| P1 | **TOU y MIP** (CN Anuales) | `contenido.bce.fin.ec/cuentas-nacionales-anuales/` | TOU, Cuadro Económico Integrado, MIP, Matriz Empleo-Ingresos, Matriz de Contabilidad Social | Anual (provisional → semidefinitiva → definitiva) | JS → D |
| P1 | **VAB cantonal y provincial** (CN Regionales) | `contenido.bce.fin.ec/cuadros-de-resultados-cuentas-nacionales-anuales-regionales/` (p. ej. `.../regionales/cantonales/corrientes_2024_cant_p.xlsx`) | VAB por rama: unas 14 cantonales, unas 47 provinciales; 2007–2024p | Anual (~2 años de rezago) | D (Excel de reporte) |
| — | IPC (INEC) | Lo carga **hogares-ecuador** (G13): leer `hogares.fact_ipc_indice_mes` | Inflación, deflactor | Mensual | No se carga aquí |
| — | Sector externo (BCE) | Lo carga **banco-central-ecuador** (G14): leer `banco_central.*` | Balanza de pagos, PII, deuda externa, IED, tipo de cambio real | Trimestral / mensual | No se carga aquí |
| — | Sector monetario (BCE) | Reservas, panoramas y oferta monetaria → **banco-central-ecuador** (G14); tasas y volumen de crédito → **benchmark-bancos** (G10) | | | No se carga aquí |
| P2 | Petróleo | BCE `/estadisticas-de-petroleo-y-minas/`; FRED `DCOILWTICO`, `DCOILBRENTEU`; EIA v2 | Producción, exportaciones, precio de la cesta | Mensual / diaria | D / API |
| P2 | IEM (BCE) | `contenido.bce.fin.ec/iem-publicaciones/` | Compendio mensual | Mensual | Respaldo; frágil para ETL |
| P3 | Banco Mundial WDI | `api.worldbank.org/v2/country/ECU/indicator/{id}?format=json` (`wbgapi`) | Comparables anuales | Anual | API sin clave |
| P3 | FMI SDMX ⚠️ | `api.imf.org/external/sdmx/3.0` (cliente `sdmx1`) | WEO, IFS, BOP, GFS | Varias | API; algunos flujos piden clave |
| P3 | CEPALSTAT ⚠️ | `api-cepalstat.cepal.org/cepalstat/api/v1/indicator/{id}/data` | Indicadores regionales | Anual | API |
| P3 | BCEData ⚠️ | `contenido.bce.fin.ec/bcedata/` | Series | — | Sin API documentada; inspeccionar las peticiones XHR |

## Interacción entre sectores (MIP)

- MIP disponibles: 2012 ampliada (245 sectores) y 2015 simétrica (71 sectores).
  ⚠️ Falta confirmar el número de industrias y productos de la base 2018 en los
  "Documentos Técnicos" de CN Anuales.
- Pipeline:
  1. Matriz de transacciones intermedias.
  2. Coeficientes técnicos A = Z·diag(x)⁻¹.
  3. Inversa de Leontief (I − A)⁻¹, con numpy.
  4. Tablas `fact_mip_coef_tecnico` y `fact_mip_leontief` (`industria_origen`,
     `industria_destino`, `anio_mip`, `coef`).
  5. Multiplicadores y encadenamientos hacia atrás y hacia adelante.
- Usar `dim_industria_cn` y `puente_ciiu_cicn` para bajar a
  CIIU y cruzar con los estados financieros por empresa.

## Empate de clasificaciones

- El BCE usa la **CICN**, que agrega CIIU rev4 (y CPCN para productos). La tabla de
  correspondencia está en el documento metodológico y se carga en `puente_ciiu_cicn`.
- `dim_industria_cn` y `puente_ciiu_cicn` son de este dominio (G18). Hoy existen vacías en
  `ref`; se crean en `produccion` y se retiran de `ref` al crear el repo.
- Las ramas regionales y del IMAEc van en `dim_industria_cn.cicn_agregado`.
- Los segmentos de crédito de la JPRF dependen de destino y tamaño, no de actividad: no
  mapearlos a industrias. El cruce crédito × actividad se hace con el volumen de crédito
  por actividad (sección o división CIIU).

## Modelo sugerido

Esquema de consumo `produccion` (internos `meta_produccion` y `staging_produccion`).

| Tabla | Grano |
|---|---|
| `fact_cn_trimestral` | trimestre × industria CICN × enfoque (oferta/demanda) × precios (corrientes/constantes) × `estado_cifra` |
| `fact_imaec_mes` | mes × sector |
| `fact_vab_cantonal_anual` | cantón × rama × año × `estado_cifra` |
| `fact_mip_*` | industria × industria × año MIP |
| `fact_petroleo_mes` | según fuente: producción y precio (las exportaciones son de `banco_central`, G14) |

Todas llevan `estado_cifra` y `fecha_publicacion`, más una vista con el último dato
vigente.
