## Context

Motivación en `proposal.md`. Kash acepta su token personal como `Bearer` en los endpoints protegidos. `GET /api/notificaciones?hoy=AAAA-MM-DD` devuelve en una respuesta los presupuestos con lo gastado, los cargos de hoy y mañana, las cuentas que quedarán en negativo en 30 días y las subidas de precio. Synap ya cifra secretos por usuario (`ISecretProtector`) y ya convive con un proveedor que falla: el calendario.

## Goals / Non-Goals

**Goals:**
- Kash sigue siendo el único dueño del dato y del cálculo.
- Un Kash caído no se nota fuera de su sección.

**Non-Goals:**
- Una capa genérica de integraciones. Hay una sola.

## Decisions

### D1. Lectura al momento por HTTP, sin copia
Synap llama a Kash cuando hace falta y no guarda la respuesta. Las llamadas son pocas: una por briefing y una al abrir «Hoy».

*Alternativa:* una copia sincronizada, como la del calendario. Duplica datos sensibles y obliga a resolver qué pasa cuando difieren. *Alternativa:* compartir base de datos. Acopla los esquemas de dos productos y además son motores distintos (PostgreSQL y MySQL).

### D2. La dirección de Kash es del despliegue, no del usuario
`Kash__BaseUrl` se configura en el servidor. Sin ella, la integración no se ofrece. Si la escribiera el usuario, el servidor haría peticiones a la dirección que cualquiera indicase. No se siguen redirecciones, para no enviar el token a otro sitio. `Kash__WebUrl`, opcional, es la web de Kash para el enlace «Abrir Kash»: la API y la web están en dominios distintos y una no se deduce de la otra.

### D3. Token propio, cifrado y de solo lectura
Se guarda en una tabla `kash_connections`, una fila por usuario: token cifrado, últimos cuatro caracteres, cuándo se conectó, si hay que reconectar y si el briefing la incluye. Al guardarlo se comprueba con una lectura real. Un 401 posterior marca «hay que reconectar», y una lectura correcta lo quita.

Synap no puede saber si un token es de solo lectura, así que Configuración pide crearlo así. El cliente HTTP de este change solo tiene operaciones de lectura.

### D4. «Hoy» pide el dinero aparte
Un endpoint propio, que la web llama después de pintar «Hoy». Así Kash no puede retrasar las tareas. En el briefing se lee con un máximo de 5 segundos, como el calendario tiene el suyo. Con el filtro por ámbito la sección se oculta, igual que los hábitos: el dinero no es de ningún ámbito.

### D5. Qué avisos justifican un briefing
Los cargos y las cuentas en negativo cuentan como contenido. Los presupuestos superados y las subidas acompañan, pero no bastan: un presupuesto superado el día 10 lo sigue estando hasta fin de mes y provocaría un mensaje diario con lo mismo.

*Alternativa:* recordar qué se avisó ya. Necesita guardar datos de Kash y rompe que el briefing pedido a mano sea igual que el automático.

### D6. Synap filtra lo que Kash deja al cliente
Kash devuelve todos los presupuestos y los cargos de hoy desde las 00:00. Synap se queda con los presupuestos cuyo gasto supera el límite y quita los cargos de hoy cuya hora ya pasó. `hoy` es la fecha local del usuario.

### D7. Los importes van a Telegram solo si se pide
Conectar Kash muestra los avisos en la web. Incluirlos en el briefing es un ajuste aparte, desactivado por defecto. El briefing se redacta sin modelo, así que nada de esto pasa por Groq. Los registros del sistema llevan usuario y motivo del fallo, nunca importes, conceptos ni token.

## Risks / Trade-offs

- [Kash cambia su respuesta] → Synap lee solo los campos que usa, y un test guarda un ejemplo de respuesta. Una forma no reconocida se trata como Kash no disponible.
- [La hora de los cargos no lleva zona] → Se interpreta en la zona del usuario; se comprueba con un cargo real.
- [Un token con acceso total] → Hasta que Kash ofrezca los de solo lectura, no se despliega.

## Migration Plan

1. Kash publica los tokens con nombre y de solo lectura.
2. Se define `Kash__BaseUrl` y se despliega el back (la migración solo crea una tabla) y después el front.

Para volver atrás basta con quitar `Kash__BaseUrl`: la integración desaparece y el resto no cambia.
