# Contrato de integración

Reglas **obligatorias** para todo repo del ecosistema. Romper una de estas reglas rompe
los cruces entre dominios.

## 1. Llaves comunes

| Concepto | Columna | Tipo | Dueño / origen |
|---|---|---|---|
| Fecha | `fecha_id` | INT `YYYYMMDD`. Un dato mensual usa el último día del mes; uno anual, el 31-dic | `ref.dim_fecha` (bancos usa la misma convención) |
| Provincia | `codigo_inec` | CHAR(2), DPA 2022 | `ref.dim_provincia` |
| Cantón | `codigo_inec` | CHAR(4), DPA 2022 | `ref.dim_canton`; bancos: `marts.dim_canton.codigo_inec` |
| Parroquia | `codigo_inec` | CHAR(6), DPA 2022 | `ref.dim_parroquia` |
| Nombre geográfico → código | — | — | `ref.alias_geografia` (se agregan alias en empresas-ecuador) |
| Parroquia histórica → vigente | `codigo_historico` → `codigo_vigente` | CHAR(6) | `ref.correspondencia_dpa` (solo con evidencia del INEC; lo que no está no se infiere) |
| Actividad económica | `ciiu_codigo` | TEXT sin punto, CIIU 4.0 nacional, cualquier nivel (`A`, `A01`, ..., `A014601`) | `ref.dim_actividad`. Base INEC; los códigos que una fuente usa y el INEC no publica se registran con `origen` de esa fuente (`es_ciiu = false` para pseudo-códigos como el V030000 del SRI) |
| Industria de cuentas nacionales | `cicn_codigo` | TEXT | `ref.dim_industria_cn` + `ref.puente_ciiu_cicn` |
| País | `codigo_numerico` (ISO 3166-1, CHAR(3)) o `alfa3` | — | `ref.dim_pais`; nombres de las fuentes por `ref.alias_pais` y numéricos retirados por ISO por `ref.alias_codigo_pais` (regiones y agregados quedan en cada dominio) |
| Rama de actividad del BCE | `rama_bce_norm` | TEXT normalizado | `ref.puente_rama_bce_ciiu` → sección CIIU (EXACTA / APROXIMADA) |
| Contribuyente / empresa | `ruc` | CHAR(13) | `empresas.dim_contribuyente`; bancos: `marts.dim_entidad.ruc` |

**¿Va en `ref` o en mi dominio?** En `ref` solo si la usan dos o más dominios (G18). Si la
usa uno, va en su esquema y se mueve a `ref` cuando aparezca el segundo.

**Necesito un valor nuevo en una dimensión común** (un alias de cantón, una CIIU, una
correspondencia de parroquias 2010→2022): se agrega en empresas-ecuador como semilla +
migración, y se consume desde el otro repo. Nunca se crea una copia local.

## 2. Ninguna llave NULL en los hechos

Un hecho nunca tiene una llave NULL. Si una fuente publica un dato geográfico o de
clasificación que no se puede resolver, por ejemplo un cantón que la fuente declara "NO
TIENE" o un nombre ambiguo, el hecho apunta a una dimensión que guarda el valor literal y
un **estado explícito** de la resolución (patrón `empresas.dim_ubicacion_reportada`,
decisión E10 de empresas-ecuador). Solo puede quedar NULL una **medida** que la fuente no
publica, con su comentario.

## 2b. No inferir atributos

Un atributo descriptivo se toma **de la fuente** o no existe. Por ejemplo, el tipo de
contribuyente sale de `TIPO_CONTRIBUYENTE` del SRI, no del tercer dígito del RUC. Si una
fuente no trae la marca, la columna no se crea para esa fuente. Las **reglas de
derivación** explícitas, como "actividad principal = la del establecimiento 1", se
permiten si están documentadas en el `architecture.md` del repo.

## 3. Nombres

- **Esquemas** (una sola base, `arquitectura_global.md`):

  | Capa | Nombre | Ejemplo | Quién lo ve |
  |---|---|---|---|
  | control | `meta_<dominio>` | `meta_empresas` | ETL |
  | staging | `staging_<dominio>` | `staging_empresas` | ETL |
  | consumo | `<dominio>` | `empresas`, `hogares`, `pagos` | `marts_lectura` |
  | común | `ref` | | `marts_lectura` |

  Bancos conserva `meta`, `staging` y `marts` hasta su renombre (G20).
- **Tablas:** `dim_*`, `fact_*`, `vw_*`, **sin prefijo de dominio**: el esquema ya lo dice
  (`empresas.dim_contribuyente`, `hogares.fact_pobreza_periodo`).
- **Columnas:** en español, `snake_case`, sin abreviaturas crípticas, con sufijo de unidad
  o tipo:

  | Sufijo | Significado |
  |---|---|
  | `_usd` | dólares |
  | `_musd` | millones de dólares |
  | `_pct` | porcentaje (0–100) |
  | `_n` | conteo |
  | `_indice` | índice |
  | `_id` | llave subrogada |
  | `codigo_*` | llave natural |
  | `fecha_*` | fechas |
- **Literales de la fuente** (estados, tipos): se guardan tal cual vienen. Si se
  traducen, va en una columna aparte.

## 4. Metadatos mínimos

| Dónde | Qué |
|---|---|
| `meta_<dominio>.schema_migrations` | archivo, sha256, fecha (un registro por repo) |
| `meta_<dominio>.source_files` | ruta, sha256, fuente, reporte, filas, `fecha_corte`, fecha de carga |
| `meta_<dominio>.corrida` | inicio, fin, fuentes, estado, código de salida |
| `meta_<dominio>.regla_calidad` / `calidad_resultado` | catálogo de reglas y resultado por corrida |
| Cada fila de staging | `source_file`, `fecha_carga`, `fecha_actualizacion` |
| Hechos revisables | `estado_cifra` (provisional, semidefinitiva, definitiva) y `fecha_publicacion` |
| Todo objeto de `ref` y de los esquemas de consumo | `COMMENT ON`: definición, unidad, fuente, frecuencia y cobertura |

## 5. Calidad mínima

Severidades:

- **ERROR** bloquea el refresco del esquema de consumo;
- **WARN** publica y registra.

Reglas mínimas en todo repo:

| Regla | Severidad |
|---|---|
| Encabezado esperado | ERROR |
| Codificación sin U+FFFD | ERROR |
| Llaves resueltas (lo que no resuelve va a `staging_<dominio>.rechazo`) | ERROR |
| Grano único | ERROR |
| FK válidas | ERROR |
| Valores de dominio aceptados | ERROR |
| Variación de filas > ±30% | WARN |
| Frescura | WARN |
| Conciliación con un total oficial, cuando exista | WARN |

## 6. Acceso

- Una sola base y un rol de ETL (`bp_etl`, dueño de los esquemas).
- Lectura: el grupo `marts_lectura` (creado por `benchmark-bancos/sql/admin/rol_lectura.sql`;
  usuario `analista`). Cada repo le otorga `USAGE`/`SELECT` solo sobre su esquema de
  consumo, en su `sql/01`. Nunca sobre `staging_*` ni `meta_*`.
- No se tocan los esquemas de otro dominio desde un repo que no es su dueño.
- El futuro asistente tendrá un rol propio de solo lectura, con permiso vista por vista
  sobre `<dominio>.vw_*` y `statement_timeout` (G16). Nunca sobre datos personales ni
  microdatos de encuestas.
