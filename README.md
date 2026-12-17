# economia-ecuador-docs

Documentación central del ecosistema de datos económicos públicos del Ecuador. **No tiene
código.** Es el punto de partida para cualquier sesión que trabaje en un dominio nuevo
(hogares, macro, asistente LLM) o que necesite cruzar dominios.

**Objetivo:** modelar los agentes económicos del país (bancos, empresas, hogares, Estado)
con datos públicos, a nivel micro y macro, para analizar cómo interactúan y cómo un sector
impacta a otro y al bienestar. A largo plazo, responder preguntas sobre la situación del
país con un LLM open source.

## Repositorios

Todos comparten **una base Postgres** (`benchmark_cartera_depositos`), cada uno en sus
esquemas (`arquitectura_global.md`).

| Repo | Dominio | Estado (2026-11-02) | Esquemas de consumo |
|---|---|---|---|
| [`benchmark-bancos`](../benchmark-bancos) | Sistema financiero: cartera, depósitos, tasas, EEFF | En producción; actualización semanal | `marts` |
| [`empresas-ecuador`](../empresas-ecuador) | Empresas + **dimensiones comunes (`ref`)** | `ref` cargado (DPA 2026, CIIU INEC); fase 1 completa: catastro RUC y series mensuales del SRI, ranking y directorio de Supercias, compras públicas de SERCOP | `empresas`, `ref` |
| [`hogares-ecuador`](../hogares-ecuador) | Personas y hogares | Esqueleto y `sql/01` aplicados; fuentes P1 perfiladas; fase 1 implementada (2026-11-30): población, remesas, bonos MIES, Registro Social, SBU (IEM), canasta, **IPC (G13)**, ENEMDU anual y diciembre con indicadores, censo 2022 agregado. Pendiente: pedidos a `ref` (`docs/roadmap.md`) | `hogares` |
| `macro-ecuador` | Cuentas nacionales, IMAEc, MIP, fiscal, petróleo | Planificado: [`dominios/macro.md`](dominios/macro.md) | `macro` |
| [`banco-central-ecuador`](../banco-central-ecuador) | El BCE como agente (reservas, panoramas, oferta monetaria) y el país frente al resto del mundo (balanza de pagos, deuda externa, IED) | Dominio **aprobado** (G14, 2026-11-30); esqueleto y `sql/01` aplicados; fuentes P1 y P2 perfiladas; modelo en `docs/modelo.md` | `banco_central` |
| [`pagos-ecuador`](../pagos-ecuador) | Sistemas de pago del BCE (SPI, CCE, SCI, CCC, SPL) y pago directo | Dominio creado (G15, 2026-12-16); cargados SPI diario por sector ordenante y beneficiario desde 2002 (con rechazos), pago directo anual 2015–2024, CCE mensual e indicadores del portal; modelo en `docs/architecture.md` | `pagos` |
| `asistente-economico` | LLM sobre todos los warehouses | Planificado: [`dominios/llm.md`](dominios/llm.md) | `llm` |

## Documentos

| Tema | Documento |
|---|---|
| Una base, esquemas por capa y dominio (medallón), portabilidad | [`arquitectura_global.md`](arquitectura_global.md) |
| Llaves comunes, convenciones de nombres, metadatos y calidad mínima (**obligatorio**) | [`contrato_integracion.md`](contrato_integracion.md) |
| Decisiones que aplican a todos los repos | [`decisiones_globales.md`](decisiones_globales.md) |
| Cómo crear un repo de dominio nuevo | [`nuevo_repo.md`](nuevo_repo.md) |
| Fuentes y modelo sugerido por dominio | [`dominios/`](dominios/) |


3. Al cerrar un hito, actualizar la tabla "Repositorios" de este README y el
   `dominios/<dominio>.md` correspondiente.
