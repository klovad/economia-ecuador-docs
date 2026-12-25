# Dominio empresas

**Repo:** [`empresas-ecuador`](https://github.com/klovad/empresas-ecuador). Ahí están el detalle y el estado
vigente: `docs/fuentes_datos.md`, `docs/architecture.md`, `docs/roadmap.md`.

Esquemas: `meta_empresas` y `staging_empresas` (internos), `empresas` y `ref` (consumo).
Además de empresas, ese repo es **dueño de las dimensiones comunes** (`ref`): fecha, DPA
provincia/cantón/parroquia, alias geográficos, CIIU 4.0 en todos sus niveles, CICN y el
puente CIIU↔CICN.

## Qué ofrece a otros dominios

| Objeto | Uso típico desde otro dominio |
|---|---|
| `ref.*` | Toda geografía, actividad, fecha (desde 1927), país (`dim_pais`, `alias_pais`) y el puente de ramas del BCE a CIIU (`puente_rama_bce_ciiu`) |
| `ref.correspondencia_dpa` | Códigos de parroquia de versiones anteriores de la DPA → parroquia vigente, solo con evidencia del INEC (E13 de empresas-ecuador) |
| `empresas.dim_contribuyente` | Catastro RUC completo del SRI, SCD2, con `tipo_contribuyente` literal de la fuente (`PERSONA NATURAL` / `SOCIEDAD`) |
| `empresas.vw_contribuyentes_canton` | Densidad empresarial por cantón × sección CIIU |
| `empresas.dim_compania`, `empresas.fact_estado_financiero_anual` | Compañías de Supercias (llave: expediente; RUC no único) y sus estados financieros anuales en USD, 2008–2025 |
| `empresas.vw_indicador_financiero_anual` | ROE, ROA, margen neto, apalancamiento y otros ratios con una sola definición |
| `empresas.fact_recaudacion_mes`, `fact_contribuyentes_activos_mes`, `fact_movimiento_ruc_mes` | Recaudación, RUC activos, inscripciones y cierres por mes (SRI 2017–) con ubicación reportada |
| `empresas.fact_adjudicacion`, `dim_parte_contratacion` | Compras públicas por proveedor y comprador (SERCOP 2015–), unión por RUC |
| `empresas.dim_ubicacion_reportada` | Ubicación tal como la publica cada fuente, con estado explícito: patrón para no dejar llaves NULL (G12) |

## Fuentes (resumen)

En orden de prioridad:

1. SRI catastro RUC;
2. Supercias ranking BI (2008–2025);
3. Supercias directorio de compañías;
4. SRI recaudación, activos, inscripciones y cierres;
5. SERCOP OCDS;
6. en la fase 2: SRI ventas (Form. 104), INEC REEM y ENESEM, crédito CFN y MAG.

Fuera del dominio:

- el VAB cantonal del BCE va a [produccion](produccion.md);
- el volumen de crédito por actividad va a benchmark-bancos.

## Convenciones de las tablas de fuentes

Las tablas de `dominios/*.md` usan:

- **D** = descarga directa con URL predecible;
- **CKAN** = API de datosabiertos.gob.ec (`/api/3/action/package_show`);
- **JS** = la página carga por JavaScript y requiere Playwright;
- **⚠️** = no verificado el día del levantamiento.

Prioridades:

- **P1** MVP;
- **P2** segunda fase;
- **P3** después;
- **✗** no automatizable o sin datos abiertos.
