Seguimiento: SergioIzq/Synap-Workspace#105

## Why

Una pregunta sobre las notas gasta normalmente tres peticiones de Groq: decidir buscar, responder y una tercera que comprueba que la respuesta no presume de una acción que no se hizo. Esa última se lanza en casi toda respuesta sin acciones, hasta en un saludo, y sale de la cuota del usuario.

La comprobación tiene además un hueco: leer el calendario o el diario cuenta como acción, y entonces no se comprueba nada. Una respuesta que lee la agenda y dice «te he puesto un recordatorio» sin ponerlo llega como cierta.

Tampoco se sabe cuánto se gasta: Groq devuelve los tokens y el límite restante en cada respuesta, y Synap los descarta.

## What Changes

- **[BACK]** La comprobación solo se hace cuando la pregunta pide una acción o la respuesta parece anunciarla, y esa acción no se ha realizado. Un saludo pasa de dos peticiones a una, y una pregunta con una búsqueda, de tres a dos.
- **[BACK]** Leer el calendario o el diario deja de desactivarla. Haber hecho una acción tampoco da por buena otra distinta.
- **[BACK]** Se guardan por día y modelo las peticiones y los tokens del asistente, y el límite restante que comunica Groq.
- **[BACK]** Si Groq rechaza una petición por límite y se libera en pocos segundos, se espera y se repite una vez. Si no, el mensaje dice cuándo volver a intentarlo.
- **[FRONT]** Configuración muestra el consumo de hoy y las peticiones que quedan.

## Scope

- Conversación global y conversaciones acotadas a una nota o etiqueta.
- Consumo del asistente, con su tabla, su consulta y su sección en Configuración.

## Non-goals

- Cambiar el modelo por defecto o aprovechar la caché: va en `evaluar-modelos-asistente`.
- Herramientas nuevas: van en `asistente-tareas-y-plan`.
- Contar lo que gastan la captura, su clasificación o la transcripción de voz.
- Histórico, gráficas o avisos de consumo.
- Límites propios de Synap, mostrar la respuesta mientras se genera o usar un modelo distinto para comprobar.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `ai-assistant`: cuándo se comprueba una respuesta, qué cuenta como acción realizada, espera breve ante el límite y registro del consumo.
- `user-settings`: consumo del asistente en Configuración.

## Impact

- Repos afectados: `back` y `front`.
- **back:** bucle del asistente y su comprobación, contrato entre la API y el servicio de IA (campos nuevos y opcionales), tabla nueva con migración y una consulta en ajustes.
- **front:** sección nueva en Configuración.
- El back se despliega antes que el front. Sin dependencias nuevas.
