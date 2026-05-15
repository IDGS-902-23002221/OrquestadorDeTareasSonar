# Reglas para generación de tareas

## Formato de tarea

```
TAREA-[número]
─────────────────────────────────────────────────
TIPO:         INICIAL | RESULTANTE
MATERIA:      [materia afectada, ver docs/materias.md] | GENERAL
CONTEXTO:     [archivos leídos para llegar a esta tarea]
PROBLEMA:     [inconsistencia o necesidad detectada]
ASIGNADO A:   [integrante según su rol]
QUÉ HACER:    [acción concreta]
ESTRUCTURA:   [ver regla abajo]
PRIORIDAD:    ALTA | MEDIA | BAJA
─────────────────────────────────────────────────
```

## Tipos de tarea

**INICIAL** — Define quién hace qué desde el principio de un módulo o sprint.
Evita que dos personas trabajen sobre lo mismo sin saberlo.

**RESULTANTE** — Nace de un error, bug o inconsistencia detectada al analizar archivos.
Siempre incluye el archivo y sección donde se encontró el problema.

## Regla de ESTRUCTURA

1. Buscar en todos los archivos disponibles si ya existe algo relacionado.
2. Si se encontró → indicar archivo y línea exacta.
3. Si no se encontró → preguntar al usuario: "No encontré estructura existente para esto. ¿Existe algo que no tengo en contexto?"
4. Si el usuario confirma que no existe → preguntar: "¿Quieres que proponga una estructura base?"
5. Esperar confirmación. Nunca proponer sin que el usuario lo autorice.

## Regla de MATERIA

Cuando detectes una inconsistencia, identificar qué materia se ve afectada según `docs/materias.md`.
Si afecta a más de una, listarlas todas.
Si no hay materias definidas aún → usar GENERAL.

## Prioridad

- **ALTA** — Bloquea a otro integrante o rompe la arquitectura base
- **MEDIA** — Inconsistencia real pero no bloquea el desarrollo inmediato
- **BAJA** — Mejora, nomenclatura o deuda técnica menor

## Qué buscar al analizar archivos

1. **RF vs implementación** — ¿Lo que está en `docs/rf.txt` existe en el código?
2. **Inconsistencias entre integrantes** — ¿Dos personas nombraron lo mismo diferente?
3. **Campos obligatorios del RF** — `zona_interior`, `tipo_incidencia`, `nivel_riesgo`, `frecuencia_alertas`, `recorridos`. ¿Están en todos los modelos de datos?
4. **Duplicidad de lógica** — ¿Dos archivos hacen lo mismo de forma diferente?
5. **Desconexión entre capas** — ¿El firmware manda datos que la app no espera?
6. **Criterios de materia** — ¿El código o diseño cumple con lo que pide cada materia en `docs/materias.md`?

## Equipo — formato cuando se defina

```
INTEGRANTE:
  nombre:          [nombre]
  rol:             [rol técnico]
  responsabilidad: [módulo o área]
  materia_owner:   [materia de la que es responsable, si aplica]
```

## Comandos que el usuario puede darte

- `"analiza concordancia entre [archivo A] y [archivo B]"`
- `"genera tareas iniciales para el módulo [nombre]"`
- `"revisa si se cumplen los criterios de la materia [nombre]"`
- `"alguien modificó [archivo], busca inconsistencias"`
- `"marca como resuelta la TAREA-[número]"`