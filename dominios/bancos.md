# Dominio bancos

**Repo:** [`benchmark-bancos`](https://github.com/klovad/benchmark-financiero), en producción y con actualización
semanal. Se analiza en [`benchmark-analisis`](https://github.com/klovad/benchmark-financiero-analisis), que solo lee.

- **Fuentes:**
  - Superbancos: CAPCOL de bancos privados y Banca Pública, y Boletín Financiero;
  - BCE: tasas semanales tsp/tsa y TasasHistorico;
  - SEPS: cooperativas S1-S3 y mutualistas.
- **Modelo:** `marts.*`, con 10 dimensiones y 10 hechos.
  - Las tablas de hechos **mezclan tipos de entidad**: siempre filtrar o agrupar por
    `dim_entidad.tipo_entidad`.
  - La cartera y los depósitos están por cantón, con `dim_canton.codigo_inec` (4) y
    `dim_provincia.codigo_inec` (2).
  - `dim_entidad.ruc` identifica a cada entidad.
  - `fecha_id = YYYYMMDD`.
- **Cómo lo leen los demás:** en la misma base, `JOIN` directo contra `marts.*`. El grupo
  `marts_lectura` de bancos es el rol de lectura de todo el ecosistema.
- **Pendiente para bancos:** el volumen de crédito por actividad económica de Superbancos
  (G10). Sirve para cruzar crédito × CIIU con empresas y con el VAB de produccion.
- **Pendiente para bancos (2026-11-02):** al cruzar con la DPA 2026 del INEC (`ref.dim_canton`)
  aparecen dos cosas: `marts.dim_canton` conserva `9001` LAS GOLONDRINAS, de la DPA 2012
  (ya no existe), y no tiene el cantón nuevo `1413` SEVILLA DON BOSCO (Morona Santiago).
  Detalle en `empresas-ecuador/docs/fuentes/inec_dpa.md`.
- **Pendiente para bancos (2026-11-03):** documentar qué cantón representa la cartera de
  CAPCOL y SEPS (¿oficina que registra el crédito o domicilio del deudor?). El primer cruce
  con empresas (`empresas-ecuador/docs/analisis/cruce_bancos_canton.md`) muestra cantones
  amazónicos con 200 o más sociedades y casi cero cartera productiva, lo que sugiere que es
  el de la oficina.
