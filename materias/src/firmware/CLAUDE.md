# CLAUDE.md — Módulo Firmware

Reglas específicas para el módulo de hardware/ESP32.
Lee este archivo cuando trabajes dentro de `src/firmware/`.

## Stack
- Microcontrolador: ESP32
- Sensores: ultrasónicos
- Comunicación: WiFi → Firebase
- Alertas: sonoras + vibración

## Documentación del módulo
`src/firmware/docs/` — diagramas de conexión, especificaciones de sensores, protocolo de envío de datos.

## Campos que este módulo debe enviar a Firebase
Según `docs/rf.txt`, el firmware es responsable de generar:
- zona_interior
- tipo_incidencia
- nivel_riesgo
- frecuencia_alertas
- recorridos

Si alguno falta en el código → generar TAREA RESULTANTE prioridad ALTA.

## Reglas
- Cualquier cambio en la estructura de datos enviados a Firebase debe notificarse a mobile y web.
- Documentar en `docs/decisiones.md` si se cambia el protocolo de envío.