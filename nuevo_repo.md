# Crear un repo de dominio nuevo

Plantilla: **pagos-ecuador** (`../pagos-ecuador`), el más pequeño. Ejemplo con
`hogares-ecuador`: paquete `hogares_ecuador` y esquemas `meta_hogares`, `staging_hogares` y
`hogares`.

El código común no se copia: viene del paquete
[`nucleo-ecuador`](https://github.com/klovad/nucleo-ecuador) (G21), con versión fija en
`pyproject.toml`.

1. **Copiar el esqueleto:**
   - `pyproject.toml`, `.python-version`, `.gitattributes`, `.env.example` y `.gitignore`;
   - `src/<paquete>/{cli.py, __main__.py, config/, nucleo/__init__.py,
     fuentes/__init__.py}`;
   - `sql/01_schema_meta.sql` y `sql/admin/rol_consumo.sql`;
   - `tests/` y `.github/workflows/`.
2. **No crear base ni rol.** El `.env` apunta a la base compartida y al rol del ETL (los
   mismos que bancos, ver `arquitectura_global.md`).
3. **No copiar `sql/02_schema_ref.sql`, `sql/03_*` ni `seeds/`.** `ref` ya existe en la
   base y su dueño es empresas-ecuador. Se usa directo (`ref.dim_canton`, ...). Si falta un
   valor, se agrega allá.
4. **Renombrar:**
   - el paquete, la CLI y la variable `<PAQUETE>_HOME`;
   - los esquemas en `sql/01` y el nombre del dominio en `config/settings.py`
     (`Dominio.desde_entorno`), de donde salen los demás;
   - los permisos de `sql/01` a `marts_lectura`: solo el esquema de consumo del dominio.
5. **Documentación del repo** (misma estructura que empresas-ecuador):

   | Documento | Contenido |
   |---|---|
   | `docs/decisiones.md` | Solo las propias del repo; las globales se enlazan |
   | `docs/fuentes_datos.md` | La tabla de `dominios/<dominio>.md`, que desde ahí se mantiene |
   | `docs/fuentes/<fuente>.md` | Perfil de columnas **real** de cada archivo antes de escribir DDL |
   | `docs/architecture.md`, `docs/calidad_datos.md`, `docs/roadmap.md` | Arquitectura, calidad y hoja de ruta |
6. **Regla de oro:** no escribir la DDL de una fuente antes de descargar una muestra y
   perfilarla (columnas, nulos, valores de dominio, grano).
7. **Al terminar cada hito**, actualizar la tabla de `README.md` y `dominios/<dominio>.md`
   en este repo central.
