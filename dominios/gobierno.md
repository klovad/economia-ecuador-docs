# Dominio gobierno: traspaso

**Planificado** (G17). El sector público como agente económico: qué recauda, en qué gasta y
cuánto debe. Todavía no hay fuentes perfiladas; ⚠️ = no confirmado.

## Fuentes

| Prio. | Fuente | URL | Contenido | Frec. | Autom. |
|---|---|---|---|---|---|
| P1 | Fiscal (MEF) | `finanzas.gob.ec/estadisticas-fiscales/` (WordPress `/wp-content/uploads/AAAA/MM/`) | SPNF y PGE (MEFP 2014), ejecución presupuestaria, deuda pública | Mensual | requests + BeautifulSoup |

## Qué no entra, porque ya tiene dueño

| Dato | Dueño |
|---|---|
| Recaudación del SRI por contribuyente, cantón y actividad | empresas (`empresas.fact_recaudacion_mes`). Aquí solo iría el total de ingresos que publica el MEF, conciliado contra ese detalle |
| Compras públicas (SERCOP) | empresas (`empresas.fact_adjudicacion`) |
| Deuda externa pública y su movimiento por instrumento (BCE) | banco_central. Aquí iría la deuda total e interna del MEF ⚠️ |
| IPC, salario básico, bonos sociales, empleo | hogares |
| PIB | produccion |

## Antes de crear el repo

1. Perfilar una muestra real de cada archivo del MEF.
2. Definir la cobertura (Presupuesto General del Estado o sector público no financiero): son
   universos distintos y no se suman.
3. Proponer el modelo y esperar la aprobación.
