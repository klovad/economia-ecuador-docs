# Dominio Banco Central: el BCE como agente y el país frente al resto del mundo

**Estado:** dominio **aprobado** el 2026-11-30 (G14). Repo [`banco-central-ecuador`](https://github.com/klovad/banco-central-ecuador)
creado: esqueleto y `sql/01` aplicados en la base compartida. El detalle vigente del modelo
está en `../banco-central-ecuador/docs/modelo.md` y los perfiles en `docs/fuentes/`; este
documento resume y enlaza.

## El agente y su alcance

El BCE es un agente propio de la economía: en dolarización no emite moneda, pero
**administra las reservas internacionales**, tiene su propio balance y **mide la relación
del país con el resto del mundo** (balanza de pagos, deuda externa, inversión extranjera).
Este dominio guarda eso y nada más.

Propuesta de nombres (G4): repo **`banco-central-ecuador`**, paquete
`banco_central_ecuador`, esquemas `meta_banco_central`, `staging_banco_central` y
**`banco_central`** (consumo).

### Qué no entra, porque ya tiene dueño

| Del portal del BCE | Dueño | Motivo |
|---|---|---|
| Tasas de interés, volúmenes tsp/tsa | bancos | Ya en producción (`marts.fact_tasas_*`, captaciones y colocaciones) |
| Balances y panoramas de las otras sociedades de depósito (IMS4–IMS7, IMS9) | bancos | Son el sistema financiero; bancos los tiene por entidad desde Superbancos y SEPS |
| Indicadores financieros (morosidad, solvencia, liquidez, ROE), encuesta de oferta y demanda de crédito | bancos | Describen a las entidades financieras |
| Remesas por parroquia | hogares | Ya perfiladas en `hogares-ecuador` (`fact_remesas_mes`). Aquí solo queda la **línea agregada** de la balanza de pagos, que se concilia contra hogares |
| IPC, canasta, SBU | hogares | Modelo propuesto de hogares. Si este dominio deflacta algo, usa `hogares.fact_ipc_indice_mes` (base jul-2025–jun-2026 = 100, historia empalmada) y no carga otro IPC. Los índices propios (ITCER base 2018, IPX, IPM, ITI) no chocan |
| IEM, cuadros de salarios (4.2.x) | hogares | Hogares toma el SBU del cuadro 4.2.2 (`IEMensual/m{NNNN}/IEM-422-e.xlsx`). Reparto por cuadro: los salarios son de hogares; los cuadros monetarios o externos de la IEM, si se usan, son de este dominio. Así la misma publicación no se carga dos veces |
| Cuentas nacionales, IMAEc, MIP, petróleo | produccion (G17) | Describen la producción del país, no al BCE |
| Finanzas públicas | gobierno (G17) | Otro agente económico |

## Fuentes (todas descarga directa de `.xlsx`, sin JavaScript)

Base: `https://contenido.bce.fin.ec/documentos/`. Las páginas índice se leen con
`requests` y traen los enlaces en el HTML.

| Prio. | Fuente | Archivo | Contenido | Frec. / desde |
|---|---|---|---|---|
| P1 | **Reservas internacionales** | `informacioneconomica/MonetarioFinanciero/ReservasInternacionales.xlsx` | Composición: posición neta en divisas, oro, tramo de reserva FMI… | Mensual 2000-01 a 2026-10; anual 1927–2025 |
| P1 | Reservas, histórico | `Estadisticas/SectorMonFin/RILD/RI.xlsx` | RMI (1990–1999) y RILD (2000–2014) | **Mensual** 1990-01 a 2014-08 (no diaria; no se actualiza) |
| P1 | **Reporte monetario semanal** | `PublicacionesNotas/Catalogo/Coyuntura/s731/BMS_DDMMAAAA.xlsx` (último: `BMS_19112026`) | 19 hojas: oferta monetaria M1/M2 (IMS1.1), panorama del BCE (IMS3), panorama monetario (IMS8), panorama financiero (IMS10) | Semanal; series mensuales desde 2006 (M1 desde 2010) |
| P1 | **Balanza de pagos** (MBP6) | `Estadisticas/SectorExterno/BalanzaPagos/boletin96/1_BP_Normalizada.xlsx` … `9_Movimiento_Deuda.xlsx` | BdP normalizada, financiamiento excepcional, PII, bienes, servicios, ingreso primario y secundario, inversión directa, movimiento de deuda | Trimestral; desde 2016 en el boletín (hay boletines 71–96) |
| P1 | **Inversión directa** por rama y país | `.../InversionExtranjera/Directa/ID_Rama.xlsx`, `ID_Pais.xlsx` | Flujo neto de IED | Anual y trimestral; desde 2000 |
| P1 | **Deuda externa** | `informacioneconomica/SectorExterno/DeudaExternaTotalMensual.xlsx`, `DeudaExternaPublica.xlsx` (+ privada) | Saldo pública y privada; movimiento: saldo inicial, desembolsos, amortizaciones, intereses | Mensual desde 2008-01; pública anual desde 1996 |
| P2 | Tipo de cambio real | `informacioneconomica/SectorExterno/IndicesTipoCambioReal-2018_100.xlsx` | ITCER efectivo y bilateral por socio (EE.UU., China, Colombia, México, Perú, Alemania, Panamá…) | Anual desde 1995 y mensual |
| P2 | Precios de comercio exterior | `informacioneconomica/SectorExterno/IndicesPrecios/sh_indices_precios_ce_ti.xlsx` | Índices de precios de exportación, importación y términos de intercambio | Mensual desde 1990-01 |
| P3 | Divisas negociadas | `documentos/MercadosInternacionales/Cotizaciones/CantidadesNegociadas/cane*.htm` | Compra y venta de divisas de entidades privadas | Mensual y trimestral (HTML) |
| P3 | Balanza comercial por países | `.../BalanzaPagos/balanzaComercial/ebcaAAAAMM.html` | Comercio por socio | Mensual (HTML; antes PDF) |

### Lo que mostró el perfil (trampas)

1. **Reportes en formato de presentación, no de tabla.** Una fila por rubro y una columna
   por periodo. La jerarquía va en la **sangría** del texto o en prefijos (`I.`, `a.`,
   `c.1.2`), y algunas filas del panorama del BCE no tienen la etiqueta en la columna A.
   Hay que pasar a filas y reconstruir el árbol al parsear.
2. **Periodos mezclados en la misma fila:** la BdP intercala `I-2016 … IV-2016, 2016`; el
   panorama pone el año en una fila y `Ene…Dic` en la siguiente; la deuda mensual pone
   `2008 Enero` y luego solo `Febrero`.
3. **Unidades distintas por archivo:** BdP, reservas, panoramas y deuda en **millones** de
   USD; la inversión directa por rama y país en **miles** de USD (el total 2001 es
   538.568, unos 539 millones).
4. **"Porcentaje" que no es porcentaje:** la columna "DEUDA PÚBLICA % PIB" trae 0,17, es
   decir una fracción.
5. **Notas al pie en las etiquetas** (`BIENES (2) (3)`, `Petroleras (2)`) y en filas sueltas
   (`(1) Datos provisionales`). Se separan del nombre: la marca de provisional alimenta
   `estado_cifra`.
6. **Vintages:** cada boletín de BdP (hoy el 96) revisa trimestres anteriores, y cada
   reporte semanal vuelve a publicar toda la serie.
7. **Países y regiones mezclados** en la IED por país (`AMÉRICA`, `COMUNIDAD ANDINA`,
   `Bolivia`…), con nombres en español y sin código ISO.
8. **Ramas propias del BCE** en la IED (9 ramas, p. ej. "Servicios prestados a las
   empresas"), no CIIU.

## Modelo (esquema `banco_central`)

La serie de reservas no es diaria: se quitó `fact_reserva_dia` y las reservas van a
`fact_cuadro_periodo` (detalle en el repo).

Comunes desde `ref`: `ref.dim_fecha`, `ref.dim_actividad` y `ref.dim_pais`.

**Pedido conjunto con hogares a empresas-ecuador (uno solo para los dos dominios):**
`ref.dim_pais` con ISO 3166-1 numérico (remesas trae `cod_pais = '840'`), alfa-3 y nombre
en español, más `ref.alias_pais` para resolver los nombres en español del BCE (IED por
país, ITCER bilateral). Las regiones y agregados (`AMÉRICA`, `COMUNIDAD ANDINA`) no van a
`ref`: se quedan en `dim_pais_reportado` con su `tipo`.

### Dimensiones

| Tabla | Grano | Contenido |
|---|---|---|
| `dim_cuadro` | cuadro publicado | Reporte de origen: `RI`, `BDP_NORMALIZADA`, `PII`, `BIENES`, `SERVICIOS`, `PANORAMA_BCE`, `PANORAMA_MONETARIO`, `PANORAMA_FINANCIERO`, `OFERTA_MONETARIA`, `DEUDA_EXTERNA_TOTAL`, `DEUDA_EXTERNA_PUBLICA`…; manual o metodología (MBP6, MEMF 2016), unidad publicada, frecuencia y si es **saldo o flujo** |
| `dim_rubro` | cuadro × código de rubro | Línea del cuadro: etiqueta **literal**, código reconstruido (`I.c.1.2`), nivel, `rubro_padre_id`, orden y signo. Es la jerarquía de los reportes (trampa 1) |
| `dim_rama_bce` | rama | Las ramas literales de la IED, con un puente documentado a `ref.dim_actividad` (sección CIIU) cuando la equivalencia es exacta; si no, `estado_resolucion = SIN_EQUIVALENTE_CIIU` |
| `dim_pais_reportado` | nombre literal | Patrón G12: nombre tal cual, `tipo` (`PAIS`, `REGION`, `AGREGADO`) desde la estructura del cuadro, `pais_id` resuelto contra `ref.dim_pais` y `estado_resolucion` |
| `dim_indice_externo` | índice | ITCER efectivo, ITCER bilateral, IPX, IPM, ITI; con año base |

### Hechos

| Tabla | Grano | Medidas | Notas |
|---|---|---|---|
| `fact_cuadro_periodo` | `fecha_id` × `rubro_id` × `periodicidad` (`MENSUAL`, `TRIMESTRAL`, `ANUAL`) | `valor_musd` | **Un hecho para todos los reportes jerárquicos** (BdP, PII, bienes, servicios, panoramas, oferta monetaria, composición de reservas, deuda). El trimestre usa el último día del trimestre. Lleva `estado_cifra`, `fecha_publicacion` y `numero_publicacion` (boletín o fecha del BMS) |
| `fact_inversion_directa_rama` | `fecha_id` × `periodicidad` × `rama_bce_id` | `flujo_neto_musd` | Convertido de miles a millones al cargar (trampa 3), anotado en el `COMMENT` |
| `fact_inversion_directa_pais` | `fecha_id` × `periodicidad` × `pais_reportado_id` | `flujo_neto_musd` | Igual; las regiones quedan con su `tipo` para no sumarlas dos veces |
| `fact_indice_externo` | `fecha_id` × `indice_externo_id` × `pais_reportado_id` (socio; `TODOS` para los efectivos) × `periodicidad` | `valor_indice` | ITCER, IPX, IPM, ITI. El anual del ITCER se guarda como se publica (no es el promedio de los meses; BC12 en el repo) |

No se cargan las columnas derivadas que el BCE agrega a algunos cuadros (variaciones,
% del PIB): se recalculan en vistas y el PIB será de produccion.

### Vistas

- `vw_reservas_mes`: RILD y composición a fin de mes.
- `vw_balanza_pagos_trimestre`: cuenta corriente, capital, financiera y errores y omisiones, en columnas.
- `vw_oferta_monetaria_mes`: M1, cuasidinero y M2.
- `vw_deuda_externa_mes`: saldo público, privado y total.
- `vw_inversion_directa_ciiu_anual`: IED anual por sección CIIU, para cruzar con `empresas`.
- `vw_cuadro_vigente`: el último valor publicado de cada rubro.

### Reglas de calidad (además de las del contrato §5)

| Código | Regla | Severidad |
|---|---|---|
| `BCE_K1` | Grano único en cada hecho | ERROR |
| `BCE_R1` | Todo rubro leído existe en `dim_rubro` de su cuadro; un rubro nuevo va a cuarentena | ERROR |
| `BCE_J1` | En cada periodo, los hijos suman al padre (±0,5 musd por redondeo) | WARN |
| `BCE_T1` | En los flujos, la suma de los cuatro trimestres es igual al anual; en los saldos, el IV trimestre es igual al anual | WARN |
| `BDP_I1` | Cuenta corriente + cuenta de capital − cuenta financiera + errores y omisiones = 0 | WARN |
| `RI_C1` | Las reservas del panorama del BCE a fin de mes coinciden con el cuadro `RESERVAS_MENSUAL` | WARN |
| `IED_C1` | La suma de ramas y la de países (solo `tipo = PAIS`) coinciden con la IED de la BdP | WARN |
| `REM_X1` | Solo desde 2025-T1 (el archivo parroquial empieza en 2025-01): el crédito de remesas de la BdP coincide con la suma de los 3 meses del trimestre en `hogares.fact_remesas_mes` con `tipo_transaccion = RECIBIDAS`; el débito, con `ENVIADAS`. Solo lectura sobre hogares. **Implementada** (`sql/06`): coincide al centavo en 2025-III a 2026-II | WARN |
| `GEO_P1` | El % de países con estado distinto de `RESUELTA` no sube entre corridas | WARN |

## Cruces que habilita

- **Empresas:** IED por sección CIIU frente a sociedades, ventas y empleo por sección.
- **Bancos:** oferta monetaria y reservas frente a depósitos y cartera del sistema.
- **Hogares:** remesas de la BdP frente al detalle parroquial.
- **Producción (cuando exista):** deuda y cuenta corriente sobre el PIB.

## Decisiones abiertas

- ~~**BC-D1.**~~ **Aprobado el 2026-11-30** como G14 (G13 la tomó hogares para el IPC).
  `banco_central` entra a `marts_lectura` y el sector externo y monetario salieron de
  `dominios/macro.md` (hoy `produccion.md`, G17).
- **BC-D2. Revisiones.** Propuesta: el hecho guarda solo el último valor publicado; las
  revisiones quedan en staging por el CDC. Hogares hace lo mismo, así que se propone como
  **decisión global** para todos los dominios. La alternativa es guardar cada boletín en
  el hecho, con `numero_publicacion` en el grano.
- **BC-D3. Historia.** Propuesta: cargar la serie completa que trae cada archivo (reservas
  desde 1927 anual, deuda pública desde 1996). La alternativa es empezar en 2000.
- ~~**BC-D4. Puente de ramas.**~~ **Resuelto el 2026-12-02:** empresas-ecuador creó
  `ref.puente_rama_bce_ciiu` (junto con `ref.dim_pais`, `ref.alias_pais` y `ref.dim_fecha`
  desde 1927; su migración 17, E12). La inversión directa ya está cargada con países y
  ramas resueltos.
