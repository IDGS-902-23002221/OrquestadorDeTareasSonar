# CLAUDE.md — Módulo Mobile

Reglas específicas para la app móvil.
Lee este archivo cuando trabajes dentro de `src/mobile/`.

## Stack
- Lenguaje: Kotlin
- Plataforma: Android
- Fuente de datos: Firebase (tiempo real)

## Documentación del módulo
`src/mobile/docs/` — flujos de pantallas, modelos de datos esperados, contratos con Firebase.

## Campos que este módulo debe recibir y mostrar
Según `docs/rf.txt`:
- zona_interior
- tipo_incidencia
- nivel_riesgo
- frecuencia_alertas
- recorridos

Si alguno no está en el modelo de datos Kotlin → generar TAREA RESULTANTE prioridad ALTA.

## Reglas
- Los nombres de campos deben coincidir exactamente con los que envía firmware.
- Si hay diferencia de nomenclatura con el módulo web → generar TAREA RESULTANTE.
- Documentar modelos de datos en `src/mobile/docs/`.