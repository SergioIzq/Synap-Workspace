Seguimiento: SergioIzq/Synap-Workspace#46

## Why

Marcar un ítem de la checklist hoy no da ninguna respuesta más allá del tachado. Un sonido breve y agradable al marcar, y uno algo más largo al terminar la checklist entera, refuerza la sensación de avance y motiva a completar todas las tareas.

## What Changes

- Al marcar un ítem de la checklist (en el detalle de la tarea y en la checklist desplegada de la lista de tareas) suena un sonido corto.
- Si con ese ítem quedan marcados todos los de la checklist, suena en su lugar un sonido algo más largo de «completado».
- Desmarcar un ítem no suena.
- El sonido se genera en el navegador, sin ficheros de audio ni dependencias nuevas.
- Nuevo interruptor «Sonido al completar» en Configuración > Apariencia, guardado en el dispositivo y activado por defecto.

## Scope

- Repos afectados: `front`.
- Checklist de tareas en el detalle de la tarea y en la vista de lista del elemento.
- Preferencia local del dispositivo en Configuración.

## Non-goals

- Sonido al cambiar el estado de una tarea (por ejemplo, al arrastrarla a «Hecha» en el tablero).
- Sincronizar la preferencia entre dispositivos (no toca el `back`).
- Elegir entre varios sonidos o ajustar el volumen.

## Capabilities

### New Capabilities

### Modified Capabilities
- `tareas`: se añade el requisito [FRONT] de sonido al marcar ítems de la checklist y su interruptor en Configuración.

## Impact

- `front`: un servicio nuevo en `core/services` que genera el sonido con Web Audio API y guarda la preferencia en `localStorage`; llamadas desde el detalle de la tarea y desde el store de tareas del elemento; interruptor en la tarjeta «Apariencia» de Configuración.
- Sin cambios de API ni de base de datos; sin dependencias nuevas.
