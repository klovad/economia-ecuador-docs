# Arquitectura global

**Una sola base Postgres para todo el ecosistema, con esquemas por capa y dominio.** Cada
dominio tiene su propio repo de código. Hoy la base es `benchmark_cartera_depositos` (la
de bancos) con el rol de ETL `bp_etl`. Más adelante se puede renombrar con
`ALTER DATABASE ... RENAME TO economia_ecuador`; habría que actualizar el `.env` de cada
repo.

```
 base benchmark_cartera_depositos (Postgres 17)
 ┌────────────────────────────────────────────────────────────────────────────┐
 │  CAPA          bancos        empresas            hogares          macro      │
 │  control       meta          meta_empresas       meta_hogares     meta_macro │  interno (ETL)
 │  staging       staging       staging_empresas    staging_hogares  staging_.. │  interno (ETL)
 │  consumo       marts         empresas            hogares          macro      │  marts_lectura
 │  común         ─────────────────────── ref ──────────────────────────────── │  marts_lectura
 │  semántica     ─────────────────────── llm (vistas anchas) ──────────────── │  rol del LLM
 └────────────────────────────────────────────────────────────────────────────┘
        ▲ JOIN directo entre esquemas de consumo: por RUC, codigo_inec, fecha_id
   análisis, Power BI, asistente-economico (solo lectura)
```

## Es una arquitectura medallón

| Medallón | Aquí | Dónde vive |
|---|---|---|
| Bronze | El archivo tal como llega | `data/raw/<fuente>/` de cada repo + `meta_<dominio>.source_files` (sha256). Sin tablas: bancos tuvo una capa `raw` en JSONB que nadie leía y la eliminó |
| Silver | Datos tipados, sin duplicados y con llaves resueltas; cuarentena de lo que no resuelve | `staging_<dominio>` |
| Gold | Esquema estrella para consumo | `<dominio>` y `ref` |
| (semántica) | Vistas anchas y métricas para el LLM | `llm` |

## Principios

1. **Una base, un esquema por capa y dominio.**
   - Los cruces entre dominios son un `JOIN` normal: sin FDW, sin credenciales entre
     bases, con un solo respaldo y un solo rol de lectura.
   - El aislamiento entre dominios lo dan los esquemas propios, un registro de
     migraciones por repo (`meta_<dominio>.schema_migrations`) y un repo de código por
     dominio. Una carga que falla en hogares no toca empresas.
2. **La capa de consumo se aísla con permisos, no con otra base.**
   - El grupo `marts_lectura` (creado por bancos) solo tiene `USAGE`/`SELECT` sobre los
     esquemas de consumo: `marts`, `ref`, `empresas`, `hogares` y `macro`.
   - No ve `staging_*` ni `meta_*`.
   - Si algún día las cargas compiten con los consumidores, la solución es una réplica de
     lectura; el modelo no cambia.
3. **`ref` tiene un solo dueño: empresas-ecuador.** Los demás lo leen; no lo copian.
4. **Bancos conserva `meta`/`staging`/`marts`**, que son el mismo patrón con nombres
   anteriores. Renombrarlos a `meta_bancos`/`staging_bancos`/`bancos` es opcional y es una
   decisión aparte, porque toca producción, `benchmark-analisis` y Power BI.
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
