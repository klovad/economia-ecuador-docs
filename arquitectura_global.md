# Arquitectura global

**Una sola base Postgres para todo el ecosistema, con esquemas por capa y dominio.** Cada
dominio tiene su propio repo de código. Hoy la base es `benchmark_cartera_depositos` (la
de bancos) con el rol de ETL `bp_etl`. Más adelante se puede renombrar con
`ALTER DATABASE ... RENAME TO economia_ecuador`; habría que actualizar el `.env` de cada
repo.

Una base (`benchmark_cartera_depositos`, Postgres 17), tres esquemas por dominio y uno común:

| Dominio | Control (interno) | Staging (interno) | Consumo (`marts_lectura`) |
|---|---|---|---|
| Bancos | `meta` | `staging` | `marts` (pasará a `bancos`, G20) |
| Empresas | `meta_empresas` | `staging_empresas` | `empresas` |
| Hogares | `meta_hogares` | `staging_hogares` | `hogares` |
| Banco Central | `meta_banco_central` | `staging_banco_central` | `banco_central` |
| Pagos | `meta_pagos` | `staging_pagos` | `pagos` |
| Producción (planificado) | `meta_produccion` | `staging_produccion` | `produccion` |
| Gobierno (planificado) | `meta_gobierno` | `staging_gobierno` | `gobierno` |
| **Común** | — | — | `ref` |

Los cruces son un `JOIN` directo entre esquemas de consumo, por RUC, `codigo_inec`,
`ciiu_codigo`, país o `fecha_id`. Los leen el análisis, Power BI y, más adelante, el
asistente, siempre con roles de solo lectura.

## Es una arquitectura medallón

| Medallón | Aquí | Dónde vive |
|---|---|---|
| Bronze | El archivo tal como llega | `data/raw/<fuente>/` de cada repo + `meta_<dominio>.source_files` (sha256). Sin tablas: bancos tuvo una capa `raw` en JSONB que nadie leía y la eliminó |
| Silver | Datos tipados, sin duplicados y con llaves resueltas; cuarentena de lo que no resuelve | `staging_<dominio>` |
| Gold | Esquema estrella para consumo y vistas de consulta por tema (`vw_*`) | `<dominio>` y `ref` |

## Principios

1. **Una base, un esquema por capa y dominio.**
   - Los cruces entre dominios son un `JOIN` normal: sin FDW, sin credenciales entre
     bases, con un solo respaldo y un solo rol de lectura.
   - El aislamiento entre dominios lo dan los esquemas propios, un registro de
     migraciones por repo (`meta_<dominio>.schema_migrations`) y un repo de código por
     dominio. Una carga que falla en hogares no toca empresas.
2. **La capa de consumo se aísla con permisos, no con otra base.**
   - El grupo `marts_lectura` (creado por bancos) solo tiene `USAGE`/`SELECT` sobre los
     esquemas de consumo (tabla de arriba).
   - No ve `staging_*` ni `meta_*`.
   - Si algún día las cargas compiten con los consumidores, la solución es una réplica de
     lectura; el modelo no cambia.
3. **`ref` tiene un solo dueño.** Hoy es empresas-ecuador; pasará a un repo propio,
   `ref-ecuador` (G19). Los demás lo leen; no lo copian. Una tabla va en `ref` solo si la
   usan dos o más dominios (G18).
4. **Bancos conserva `meta`/`staging`/`marts`**, que son el mismo patrón con nombres
   anteriores. Se renombrarán a `meta_bancos`/`staging_bancos`/`bancos` al final del plan
   (G20), con vistas temporales, porque toca producción, `benchmark-analisis` y Power BI.
5. **Todos los repos tienen la misma forma:**
   - código por fuente con un contrato común;
   - migraciones `sql/NN`;
   - SQL puro para `staging → consumo`;
   - las mismas reglas de calidad mínimas.

## Portabilidad a otro motor

1. **Solo tres niveles de nombres (`base.esquema.tabla`).** Al pasar a un motor con
   catálogos, el mapeo es mecánico:

   | Postgres | Databricks / Snowflake |
   |---|---|
   | `staging_<dominio>.t` | `staging.<dominio>.t` |
   | `meta_<dominio>.t` | `meta.<dominio>.t` |
   | `<dominio>.t` y `ref.t` | `gold.<dominio>.t` y `gold.ref.t` |

   Es un renombre determinista: se puede aplicar y probar con `sqlglot` sobre todo el SQL.
2. **Los archivos de `data/raw` son la fuente de verdad.** Para migrar de motor se recrea
   el esquema y se reprocesa desde ellos; no se exporta de una base a otra.
3. **Lo específico de Postgres se aísla** en el módulo de carga de cada repo (`COPY`,
   `ON CONFLICT`) y se inventaría: ver "Portabilidad de motor" en
   `benchmark-bancos/docs/architecture.md`. Nada de PL/pgSQL de negocio ni triggers.

## Flujo dentro de cada repo

```
fuente pública → data/raw/<fuente>/ (sha256 en meta_<dom>.source_files)
  → parsear (llaves resueltas; lo que no resuelve → staging_<dom>.rechazo)
  → staging_<dom>.<fuente>_<reporte> (COPY + CDC por columnas)
  → reglas de calidad (ERROR bloquea la publicación)
  → <dom>.dim_* / fact_* / vw_*  (COMMENT ON en todo)
```
