# Asistente LLM sobre los datos del ecosistema: traspaso

**No tiene esquema propio** (G16): lee las vistas `<dominio>.vw_*` de cada dominio.

Objetivo: un LLM open source que responda preguntas sobre la situación del país usando
los dominios del ecosistema (`README.md`).

## Arquitectura recomendada: agente + capa semántica

| Enfoque | Veredicto |
|---|---|
| Text-to-SQL directo sobre marts | Se equivoca en joins, bases de precios y unidades. Solo como último recurso |
| Capa semántica (dbt MetricFlow, Cube, Wren AI, Vanna) | El LLM elige métrica, dimensiones y filtros, y el SQL lo genera el motor: determinista y auditable |
| RAG sobre documentos (boletines BCE/MEF, informes FMI) | Aporta el "por qué"; no sirve para cifras |
| **Agente con herramientas (MCP de solo lectura)** | **Recomendado**: combina los tres anteriores |

Herramientas del servidor MCP:

- `buscar_metricas`: búsqueda vectorial sobre métricas y glosario, con pgvector;
- `consultar_metrica`: SQL generado por la capa semántica;
- `sql_libre`: solo sobre las vistas autorizadas de cada dominio, con `statement_timeout`;
- `buscar_documentos`: RAG sobre PDFs.

Como base del servidor sirven Postgres MCP Pro o MCP Toolbox for Databases, siempre con un
rol `readonly`.

## Modelos (locales, con vLLM u Ollama)

Verificar antes en el leaderboard de BIRD; parte de las cifras de referencia viene de
fuentes secundarias.

- **Orquestador en español:** Qwen3-30B-A3B (MoE; cabe cuantizado en una GPU de 24 GB) o
  Qwen3-32B. Alternativas: gpt-oss-20b, o gpt-oss-120b con más hardware.
- **SQL especializado:** Arctic-Text2SQL-R1 (7B/14B/32B), OmniSQL o XiYan-SQL. Están
  ajustados en inglés: el orquestador normaliza la pregunta antes de pasársela.
- **Embeddings:** bge-m3 o multilingual-e5-large.

## Qué debe cumplir cada repo desde ya

Son obligatorias en todos los repos (`contrato_integracion.md`):

1. Nombres en español con sufijo de unidad (`_usd`, `_pct`, `_indice`).
2. `COMMENT ON` en cada tabla y columna, con definición, unidad, fuente, frecuencia y
   cobertura.
3. Métricas canónicas versionadas (semantic models de dbt), con sinónimos.
4. `estado_cifra` y `fecha_publicacion` en todo hecho revisable.
5. Vistas anchas por tema en su propio esquema (`<dominio>.vw_*`): un grano por vista, sin joins, con
   variaciones ya calculadas.
6. Un glosario de términos locales (SPNF, cesta Oriente/Napo, RUC, CIIU...).
7. Un banco de 50 a 100 pares pregunta → SQL validados, que sirve de few-shot y de
   evaluación.

## Dónde construirlo

En un repo propio (p. ej. `asistente-economico`) que solo lee. Se conecta a la base
compartida con un rol de solo lectura y nunca escribe en ella.

## Permisos

El rol del asistente recibe `SELECT` vista por vista, no sobre esquemas completos. Quedan
fuera los datos personales (`empresas.hist_representante_compania`) y los microdatos de
encuestas (`hogares.fact_enemdu_persona`, `hogares.fact_enemdu_hogar`): responde con los
agregados oficiales.
