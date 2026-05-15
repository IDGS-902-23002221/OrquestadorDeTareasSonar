# CLAUDE.md — Módulo Web

Reglas específicas para el panel web.
Lee este archivo cuando trabajes dentro de `src/web/`.

## Stack
- Framework: Angular
- Visualización: Matplotlib (integrado vía Python)
- Fuente de datos: Firebase (tiempo real) + SQL Server (histórico)

## Documentación del módulo
`src/web/docs/` — wireframes, estructura de componentes, contratos de API.

## Campos que este módulo debe consumir y visualizar
Según `docs/rf.txt`:
- zona_interior
- tipo_incidencia
- nivel_riesgo
- frecuencia_alertas
- recorridos

Si alguno no aparece en los componentes o servicios Angular → generar TAREA RESULTANTE prioridad ALTA.

## Reglas
- Los nombres de campos deben coincidir exactamente con los que envía firmware y consume mobile.
- Si hay diferencia de nomenclatura con el módulo mobile → generar TAREA RESULTANTE.
- Documentar estructura de componentes en `src/web/docs/`.