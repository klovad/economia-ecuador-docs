# Datos económicos del Ecuador

Este proyecto reúne datos públicos del Ecuador (bancos, empresas, hogares, Banco Central y
pagos) en **una sola base de datos**, limpios y conectados entre sí. Permite responder
preguntas que cruzan temas, por ejemplo cómo se mueven las remesas frente al crédito de un
cantón.

Este repositorio **no tiene código**: explica cómo encaja todo. El código está en un
repositorio por tema.

## 1. Qué datos hay

| Repositorio | Qué contiene | Esquema en la base | Estado |
|---|---|---|---|
| [`benchmark-financiero`](https://github.com/klovad/benchmark-financiero) (en estos documentos, `benchmark-bancos`) | Cartera, depósitos, tasas y balances de bancos, cooperativas y mutualistas | `marts` | En uso |
| `empresas-ecuador` | Registro de contribuyentes, estados financieros, recaudación, compras públicas y las **dimensiones comunes** | `empresas`, `ref` | En uso; publicación pendiente |
| [`hogares-ecuador`](https://github.com/klovad/hogares-ecuador) | Población, empleo, inflación, salarios, canasta, remesas, bonos y censo | `hogares` | En uso |
| [`banco-central-ecuador`](https://github.com/klovad/banco-central-ecuador) | Reservas, dinero en circulación, balanza de pagos, deuda externa, inversión y comercio por país | `banco_central` | En uso |
| [`pagos-ecuador`](https://github.com/klovad/pagos-ecuador) | Transferencias interbancarias (SPI), cámaras de compensación y pago directo | `pagos` | En uso |
| [`nucleo-ecuador`](https://github.com/klovad/nucleo-ecuador) | Código que comparten los demás; se instala solo | — | En uso |
| `produccion-ecuador` | PIB, actividad mensual, relaciones entre industrias, petróleo | `produccion` | [Planificado](dominios/produccion.md) |
| `gobierno-ecuador` | Ingresos, gasto y presupuesto público | `gobierno` | [Planificado](dominios/gobierno.md) |

## 2. Cómo funciona

Todos los repositorios siguen el mismo camino, en cuatro pasos:

```
1. Descargar      archivo oficial, sin tocar            data/raw/ (no se publica)
2. Limpiar        datos con tipo, sin duplicados        staging_<tema>
3. Revisar        reglas de calidad; un error grave     meta_<tema>
                  impide publicar
4. Publicar       tablas listas para consultar          <tema>
```

Palabras que se repiten en los documentos:

| Término | Significado |
|---|---|
| **Dominio** | Un tema con su repositorio y su esquema (bancos, hogares…) |
| **Esquema** | Una carpeta de tablas dentro de la base |
| **Hecho** (`fact_*`) | Tabla con las mediciones: montos, conteos, índices |
| **Dimensión** (`dim_*`) | Tabla que describe: fechas, cantones, países, actividades |
| **Vista** (`vw_*`) | Consulta ya preparada, lo más fácil de usar para empezar |
| **`ref`** | Dimensiones que comparten varios dominios; permiten cruzarlos |

El detalle está en [`arquitectura_global.md`](arquitectura_global.md).

## 3. Cómo ponerlo en marcha

**Necesitas:** Windows, macOS o Linux, [Git](https://git-scm.com/),
[uv](https://docs.astral.sh/uv/) y PostgreSQL 17.

**Paso 1. Clonar los repositorios en la misma carpeta.** El primero se clona con el nombre
`benchmark-bancos`, que es como lo citan los documentos:

```powershell
git clone https://github.com/klovad/benchmark-financiero.git benchmark-bancos
git clone https://github.com/klovad/hogares-ecuador.git
git clone https://github.com/klovad/banco-central-ecuador.git
git clone https://github.com/klovad/pagos-ecuador.git
```

`empresas-ecuador` crea las dimensiones comunes que usan los demás y **todavía no está
publicado**. Hasta entonces se puede leer el código y correr las pruebas de hogares, Banco
Central y pagos, pero no cargar sus datos en una base nueva.

**Paso 2. Crear la base y el usuario.** Se hace una sola vez, desde `benchmark-bancos`,
siguiendo su [Quickstart](https://github.com/klovad/benchmark-financiero#quickstart).
Cambia ahí la contraseña de ejemplo por una propia.

**Paso 3. Preparar cada repositorio.** Dentro de su carpeta:

```powershell
uv sync                    # instala lo necesario
copy .env.example .env     # luego edita .env con la contraseña del paso 2
```

**Paso 4. Cargar los datos, en este orden.** Cada uno necesita a los anteriores:

| Orden | Repositorio | Comandos |
|---|---|---|
| 1 | `benchmark-bancos` | los de su Quickstart |
| 2 | `empresas-ecuador` | `uv run empresas-ecuador migrate`, `… ref`, `… actualizar` |
| 3 | `hogares-ecuador` | `uv run hogares-ecuador migrate`, `… actualizar` |
| 4 | `banco-central-ecuador` | `uv run banco-central-ecuador migrate`, `… actualizar` |
| 5 | `pagos-ecuador` | `uv run pagos-ecuador migrate`, `… actualizar` |

`migrate` crea las tablas y `actualizar` descarga y carga lo nuevo. Se pueden repetir sin
duplicar datos.

**Paso 5. Consultar.** Por ejemplo, las reservas internacionales de los últimos seis meses:

```sql
SELECT d.fecha, r.*
FROM banco_central.vw_reservas_mes r
JOIN ref.dim_fecha d USING (fecha_id)
ORDER BY d.fecha DESC
LIMIT 6;
```

Cada tabla y columna tiene su descripción, unidad y fuente guardadas en la misma base.

## 4. Dónde leer más

| Si quieres… | Lee |
|---|---|
| entender la base y sus esquemas | [`arquitectura_global.md`](arquitectura_global.md) |
| saber con qué columnas se cruzan los temas y qué reglas cumplen todos | [`contrato_integracion.md`](contrato_integracion.md) |
| saber por qué se hizo así y qué falta | [`decisiones_globales.md`](decisiones_globales.md) |
| conocer las fuentes de cada tema | [`dominios/`](dominios/) |
| agregar un tema nuevo | [`nuevo_repo.md`](nuevo_repo.md) |

## Origen de los datos

Todos los datos vienen de fuentes públicas: Banco Central del Ecuador, INEC, SRI,
Superintendencia de Compañías, Superintendencia de Bancos, SEPS, SERCOP, Registro Social y
Ministerio de Inclusión. Este proyecto no es oficial ni representa a esas instituciones. Los
archivos descargados no se publican aquí.
