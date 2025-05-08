# 4. Base de Datos

## Estado actual

Actualmente, no se utiliza una base de datos SQLite, sino que la información se exporta en archivos `.json` y `.txt`, organizados por entidad (`robots`, `técnicos`, `mantenimientos`). Esta solución permite una trazabilidad básica y persistencia de datos local.

## Plan futuro

Se prevé la integración de una base de datos SQLite con las siguientes tablas:

- `robots`: Información sobre los robots (modelo, ID, tipo)
- `mantenimientos`: Registros de mantenimientos realizados
- `tecnicos`: Información de técnicos asignados

Se aplicarán claves foráneas y restricciones para garantizar la integridad de los datos.