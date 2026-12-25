# Dominio Pagos: SPI, pago directo y los sistemas de pago del BCE

**Estado:** dominio **creado** el 2026-12-16 (G15). Repo [`pagos-ecuador`](https://github.com/klovad/pagos-ecuador):
migraciones `01`–`06` aplicadas en la base compartida y cuatro fuentes cargadas. El detalle
vigente está en `../pagos-ecuador/docs/` (`architecture.md`, `decisiones.md`,
`fuentes/`); este documento resume y enlaza.

## El dominio y su alcance

Los **flujos de dinero entre entidades financieras** que liquida el BCE: el Sistema de
Pagos Interbancarios (SPI), la Cámara de Compensación Especializada (CCE), el pago directo
(transferencias en tiempo real de la ACH-TETR de Banred, que se liquidan en la CCE) y los
montos de SCI, cámara de cheques, SPL y recaudación que publica el portal.

Nombres (G4): repo **`pagos-ecuador`**, paquete `pagos_ecuador`, esquemas `meta_pagos`,
`staging_pagos` y **`pagos`** (consumo). Repo aparte de banco-central-ecuador
(G15).

**Solo datos públicos.** Lo más fino es día × cuenta de la entidad en el BCE. El detalle
por persona (ordenante, beneficiario, cédula) solo existe en archivos operativos del BCE,
Banred y cada entidad, bajo sigilo bancario y LOPDP, y no entra al ecosistema.

### Qué no entra, porque ya tiene dueño

| Dato | Dueño | Motivo |
|---|---|---|
| Reservas, panoramas, oferta monetaria | banco_central | G14 |
| Saldos, cartera, depósitos y tasas por entidad | bancos | Ya en producción |
| PIB | produccion (planificado) | Aquí solo la razón al PIB que **publica** el BCE |

## Fuentes

| Fuente | Acceso | Contenido | Grano / desde |
|---|---|---|---|
| Indicadores del portal (`datos_pagos.json`) | Descarga directa | SPI, SCI, CCC, SPL, recaudación (musd); SPI/PIB y SCI/PIB | Mensual desde 2010-01 |
| **SPI** Público/Privado y Sectores Entidades Beneficiarias | Síntesis (SAP BusinessObjects): Exportar → CSV → Datos, con Playwright | Órdenes por sector ordenante o beneficiario, **estado final** (acreditada o 20 motivos de rechazo) y cuenta beneficiaria en el BCE | **Diario desde 2002-08-28** |
| CCE Totales | Síntesis | Monto ordenado bilateral y haber multilateral | Mensual desde 2008-07 |
| Documento estadístico de infraestructuras de mercado financiero | PDF anual | **Pago directo** (ACH-TETR): valor y operaciones | Anual 2015–2024 |

### Lo que mostró el perfil

1. **El SPI es mucho más fino de lo que muestran las tablas del portal:** el proveedor de
   datos de Síntesis trae día × sector × estado × cuenta (3,9 millones de filas). Las
   liquidadas concilian al centavo con el Documento estadístico (2024: 173.980,77 musd y
   123,88 millones de operaciones; también por sector).
2. **"Codigo Ifi" no es la entidad sino el estado final de la orden.** La cuenta en el BCE
   no dice a qué entidad pertenece, y su sector cambia en el tiempo: no hay cruce por RUC
   con bancos.
3. **Pago directo no es público mensual ni por entidad.** La CCE mensual no lo sustituye
   (2024: 19.689 musd contra 39.984 de la ACH-TETR) y no se rotula como tal (G7).

## Modelo (esquema `pagos`)

| Tabla | Grano |
|---|---|
| `fact_spi_dia` | día × sector ordenante × estado final × cuenta beneficiaria |
| `fact_spi_beneficiario_dia` | día × sector beneficiario × estado final × cuenta beneficiaria |
| `fact_sistema_pago_anio` | año × sistema (hoy pago directo, `ACH_TETR`) |
| `fact_cce_mes` | mes |
| `fact_indicador_pagos_mes` / `_anio` | mes o año × indicador del portal |
| `dim_sistema_pago`, `dim_indicador_pagos`, `dim_sector_participante`, `dim_estado_orden`, `dim_cuenta_bce` | |
| `vw_spi_mes`, `vw_spi_beneficiario_mes`, `vw_spi_rechazo_mes` | Mensual por sector y por motivo de rechazo |

## Cruces que habilita

- **bancos:** pagos por sector (bancos privados, cooperativas, mutualistas, públicas) frente
  a depósitos y cartera del mismo tipo de entidad (`marts.dim_entidad.tipo_entidad`).
- **banco_central:** el BCE como ordenante del sector público en el SPI frente al panorama
  del BCE.
- **produccion**, cuando exista: pagos sobre el PIB con una sola definición de PIB.

## Pendiente

Ver `../pagos-ecuador/docs/roadmap.md`: corrida programada, SCI/CCC/SPL desde Síntesis, y
la entidad de cada cuenta en el BCE si el BCE publica el catálogo.
