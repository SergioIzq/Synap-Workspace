# briefing Specification

## Purpose

Tells a user, once each morning and without being asked, what their notes and reminders have waiting for them that day, so that nothing they captured and forgot stays invisible until they happen to search for it.

## Requirements

### Requirement: A briefing is sent once a day at the hour the user chose
The system SHALL send an enabled user one briefing of its own accord per calendar day, on the day as it falls in that user's own timezone, at or after the local hour they chose. It SHALL NOT send a second briefing for a day it has already sent one for, whatever happens in between — the process restarting, the sweep running more than once, or delivery being retried. When the hour passes while the system is not running, or delivery cannot be attempted, the briefing SHALL still be sent later the same local day, and SHALL NOT be sent once that day is over.

#### Scenario: Sent at the chosen hour
- **WHEN** the local time in a user's timezone reaches the hour they chose, and they have not had a briefing today
- **THEN** their briefing is sent to their linked Telegram chat, and the day is recorded as briefed

#### Scenario: Not sent twice in a day
- **WHEN** the sweep runs again later the same local day for a user who has already been briefed
- **THEN** no second briefing is sent

#### Scenario: Before the chosen hour
- **WHEN** the sweep runs on a local day whose chosen hour has not arrived yet
- **THEN** no briefing is sent, and the day stays unbriefed

#### Scenario: The system was down at the hour
- **WHEN** the system starts again on the same local day, after the chosen hour has passed unattended
- **THEN** the briefing for that day is sent

#### Scenario: The day is over
- **WHEN** the system starts again on the following local day, having missed yesterday's hour entirely
- **THEN** yesterday's briefing is not sent, and only the new day's is considered

#### Scenario: Each user on their own clock
- **WHEN** two users in different timezones have chosen the same local hour
- **THEN** each is briefed when that hour arrives where they are, not at the same instant

### Requirement: What a briefing contains
A briefing SHALL report, for the user it belongs to and no one else: the reminders that fall due on that local day, the notes the user has marked as in progress, the notes the user has marked as pending, and the notes created recently that carry no tag. A note the user has marked as paused SHALL NOT be reported while it was paused recently, and SHALL be reported among the pending notes once it has stood paused for longer than a period the system fixes, saying how long it has been paused. A note carrying no status SHALL NOT be reported as work. Every item SHALL be identifiable — a reminder by its text and its local due time, a note by its title or, having none, by a preview of its text. Each section SHALL be left out when it has nothing in it, and a count SHALL say how many items a section stands for when it shows only some of them.

#### Scenario: Today's reminders
- **WHEN** a user has reminders falling due on the local day being briefed
- **THEN** the briefing lists them with their text and the local time they are due

#### Scenario: Notes in progress
- **WHEN** a user has notes marked as in progress
- **THEN** the briefing lists them in a section of their own, identified by title or by a preview when they have no title

#### Scenario: Pending notes
- **WHEN** a user has notes marked as pending
- **THEN** the briefing lists them in a section of their own, separate from the notes in progress

#### Scenario: A recently paused note stays quiet
- **WHEN** a user has a note they paused recently
- **THEN** the briefing does not mention it at all

#### Scenario: A long-paused note resurfaces
- **WHEN** a user has a note that has stood paused for longer than the period the system fixes
- **THEN** the briefing lists it among the pending notes, saying how long it has been paused

#### Scenario: Open threads
- **WHEN** a user has notes whose text contains words such as "TODO", "pendiente" or "revisar", but carries no status
- **THEN** the briefing does not list them on account of what their text says: a note is reported as work only when the user marked it so

#### Scenario: A note without a status is not reported as work
- **WHEN** a user has notes that carry no status, whatever their text says
- **THEN** none of them appears among the notes in progress or the pending notes

#### Scenario: Completed notes are not reported
- **WHEN** a user has notes marked as completed
- **THEN** none of them appears in the briefing

#### Scenario: Untagged notes
- **WHEN** a user has recently created notes that carry no tag
- **THEN** the briefing lists them, identified by title or by a preview when they have no title

#### Scenario: An empty section is left out
- **WHEN** a user has nothing to report in one of the sections
- **THEN** that section does not appear in the briefing at all, rather than appearing empty

#### Scenario: Nothing marked at all
- **WHEN** a user has marked none of their notes with any status
- **THEN** neither the in-progress nor the pending section appears, and the rest of the briefing is unaffected

#### Scenario: More items than are shown
- **WHEN** a section has more items than the briefing shows
- **THEN** the briefing says how many there are in total

#### Scenario: A briefing never crosses users
- **WHEN** a briefing is built for a user
- **THEN** it contains only that user's own notes and reminders

### Requirement: Nothing to report means nothing is sent unasked
When a briefing the system sends of its own accord would contain no items in any of its sections, it SHALL NOT be sent, and SHALL treat the day as briefed so that the same empty day is not reconsidered later. From the money section, only charges and accounts about to go negative SHALL count as items for this purpose: exceeded budgets, price increases and the notice that Kash could not be read SHALL NOT be enough on their own. A daily message that arrives with nothing in it trains the user to stop reading it.

#### Scenario: Empty day
- **WHEN** the chosen hour arrives for a user with no reminders due, no untagged notes and no open threads
- **THEN** no message is sent, and no second attempt is made for that day

#### Scenario: Items appear later the same day
- **WHEN** a user whose day was passed over as empty creates notes later that same day
- **THEN** they are not briefed again that day; those items are considered for the following day's briefing

#### Scenario: Solo un presupuesto superado
- **WHEN** llega la hora elegida y lo único que hay es un presupuesto superado en Kash
- **THEN** no se envía ningún mensaje

#### Scenario: Solo un cargo de mañana
- **WHEN** llega la hora elegida y lo único que hay es un cargo de Kash para mañana
- **THEN** el briefing se envía con ese cargo

### Requirement: The briefing is off until the user turns it on
The system SHALL NOT send briefings to a user who has not asked for them. An authenticated user SHALL be able to turn the briefing on and off and to choose the local hour it arrives, SHALL be shown its current state, and the setting SHALL be theirs alone. Turning it off SHALL stop delivery from that moment, without deleting anything.

#### Scenario: Off by default
- **WHEN** a user has never configured the briefing
- **THEN** they receive none, whatever their notes contain

#### Scenario: Turning it on
- **WHEN** a user turns the briefing on and chooses a local hour
- **THEN** the setting is stored for that user, and the briefing arrives from the next time that hour comes round

#### Scenario: Changing the hour
- **WHEN** a user who has already been briefed today moves the hour to a later one that same day
- **THEN** no second briefing is sent today, and tomorrow's arrives at the new hour

#### Scenario: Turning it off
- **WHEN** a user turns the briefing off
- **THEN** no further briefings are sent, and their notes, reminders and settings are otherwise unchanged

#### Scenario: One user's setting is not another's
- **WHEN** a user turns the briefing on
- **THEN** no other user's briefing setting changes

### Requirement: A briefing that cannot be delivered says so rather than vanishing
Telegram SHALL be the only channel. A user who has turned the briefing on but has no linked Telegram chat SHALL NOT be briefed, SHALL be told in the web app that the briefing cannot arrive until they connect Telegram, and the system SHALL record that it was withheld — once for that user, not on every sweep. When delivery is attempted and fails, the failure SHALL be recorded with the reason it actually failed, the day SHALL NOT be recorded as briefed, and the briefing SHALL be attempted again while the local day lasts. A failure for one user SHALL NOT stop the other users due at that moment from being briefed.

#### Scenario: Briefing on, Telegram not connected
- **WHEN** the chosen hour arrives for a user who has turned the briefing on but has no linked Telegram chat
- **THEN** nothing is sent, the web app tells them to connect Telegram for it to arrive, and the system records once that the briefing was withheld

#### Scenario: Delivery fails
- **WHEN** sending a briefing to Telegram fails
- **THEN** the failure is recorded with its actual cause, the day is not recorded as briefed, and it is attempted again later the same local day

#### Scenario: One failure does not stop the rest
- **WHEN** sending one user's briefing fails while other users are due at the same moment
- **THEN** the other users are still briefed

#### Scenario: Delivery turned off for the deployment
- **WHEN** Telegram delivery is turned off for the whole deployment
- **THEN** no briefings are sent and none are recorded as sent, exactly as reminders behave in that state

### Requirement: A briefing can be asked for at any moment
A user SHALL be able to ask for their briefing on demand and receive it straight away, from the web app and from the messaging bot alike, and it SHALL be the same briefing the system would send of its own accord, built from their data as it stands at that moment. Asking for one SHALL NOT count as the day's automatic briefing: the automatic one still arrives at its hour, and the user MAY ask as many times as they like. Unlike the automatic one, a briefing that was asked for SHALL always answer, saying plainly that there is nothing to report when there is nothing — a request that produces silence is indistinguishable from one that failed. It SHALL be subject to the same delivery conditions and SHALL contain only the asking user's own data.

#### Scenario: Asked for from the web app
- **WHEN** a user asks for their briefing from the web app
- **THEN** it is built from their data as it stands and delivered to their linked chat

#### Scenario: Asked for from the bot
- **WHEN** a user who has linked their chat asks the bot for their briefing
- **THEN** the same briefing is delivered to that chat

#### Scenario: Asking does not consume the day
- **WHEN** a user asks for their briefing before the hour they chose, and that hour later arrives
- **THEN** the automatic briefing is still sent that day

#### Scenario: Asked for twice
- **WHEN** a user asks for their briefing again minutes after the last one
- **THEN** it is delivered again, rebuilt from their data at that moment

#### Scenario: Asked for with nothing to report
- **WHEN** a user asks for their briefing on a day with no reminders due, no untagged notes and no open threads
- **THEN** they are told there is nothing to report, rather than receiving no answer

#### Scenario: Asked for before the briefing was ever turned on
- **WHEN** a user who has never turned the briefing on asks for one
- **THEN** it is delivered, because asking is not the same as subscribing, and no automatic briefing starts arriving

#### Scenario: Asked for without a linked chat
- **WHEN** a user with no linked Telegram chat asks for their briefing from the web app
- **THEN** nothing is sent and they are told to connect Telegram first

#### Scenario: The bot is asked by an unknown chat
- **WHEN** a chat that is not linked to any account asks the bot for a briefing
- **THEN** no briefing is sent and the reply reveals nothing about any account

#### Scenario: A requested briefing never crosses users
- **WHEN** a user asks for their briefing
- **THEN** it contains only their own notes and reminders, whichever way they asked

### Requirement: El briefing incluye los eventos del día
Para un usuario con un calendario conectado, el briefing SHALL incluir una sección con los eventos de sus calendarios activos en el día local que se resume. Los eventos SHALL leerse de la copia de Synap y ordenarse por hora de inicio, cada uno con su título y su hora local de inicio, o indicando que dura todo el día.

Cuando los eventos del día vienen de calendarios ligados a más de un ámbito, o de calendarios con y sin ámbito, la sección SHALL agruparlos bajo el nombre de cada ámbito, en el orden del árbol de ámbitos del usuario, y después bajo «Otros» los de calendarios sin ámbito o ligados a un ámbito archivado. Si todos pertenecen a un mismo grupo, SHALL listarlos sin agrupar.

Bajo cada evento SHALL enlazar como mucho un número de notas relacionadas que fija el sistema, buscadas por el sentido y las palabras del título del evento entre las notas del propio usuario, y SHALL omitir el enlace cuando ninguna nota es lo bastante relevante. La sección SHALL ser la primera del briefing, SHALL omitirse cuando el día no tiene eventos, y SHALL indicar el total cuando muestra solo algunos. Los eventos SHALL contar como contenido: un día con eventos y nada más no es un día vacío. Esto SHALL aplicarse igual al briefing automático y al pedido bajo demanda.

#### Scenario: Eventos del día
- **WHEN** un usuario con calendario conectado tiene tres reuniones hoy
- **THEN** el briefing empieza con una sección que las lista por hora de inicio con su título y su hora local

#### Scenario: Eventos de trabajo y personales
- **WHEN** un usuario tiene hoy dos reuniones en un calendario ligado a «Trabajo» y una cena en un calendario sin ámbito
- **THEN** la sección muestra las reuniones bajo «Trabajo» y la cena bajo «Otros»

#### Scenario: Un solo ámbito
- **WHEN** todos los eventos de hoy de un usuario vienen de calendarios ligados a «Universidad»
- **THEN** la sección los lista sin agrupar

#### Scenario: Calendario desactivado fuera del briefing
- **WHEN** un usuario tiene eventos hoy en un calendario que ha desactivado
- **THEN** esos eventos no aparecen en el briefing

#### Scenario: Evento con notas relacionadas
- **WHEN** el usuario tiene hoy una "Revisión de código del módulo de pagos" y notas sobre el módulo de pagos
- **THEN** bajo ese evento aparecen enlaces a esas notas, como mucho el número que fija el sistema

#### Scenario: Evento sin notas relacionadas
- **WHEN** ningún contenido del usuario es lo bastante relevante para un evento
- **THEN** el evento aparece sin notas, en vez de con notas que no tienen relación

#### Scenario: Evento de todo el día
- **WHEN** el usuario tiene hoy un evento de todo el día
- **THEN** aparece indicando que dura todo el día, antes de los eventos con hora

#### Scenario: Día sin eventos
- **WHEN** el calendario del usuario no tiene eventos hoy
- **THEN** la sección de calendario no aparece y el resto del briefing no cambia

#### Scenario: Solo eventos
- **WHEN** a la hora elegida un usuario tiene eventos hoy y nada más que contar
- **THEN** el briefing se envía con la sección de calendario

#### Scenario: Sin calendario conectado
- **WHEN** un usuario sin calendario conectado recibe su briefing
- **THEN** no aparece ninguna sección de calendario ni ningún aviso sobre el calendario

### Requirement: Un calendario ilegible no detiene el briefing
Antes de construir el briefing de un usuario con calendario conectado, el sistema SHALL intentar sincronizar sus calendarios durante un tiempo acotado que fija el sistema, y después SHALL leer la copia, que siempre responde. Cuando la sincronización falla, no termina a tiempo o la conexión necesita reconectarse, el briefing SHALL construirse y enviarse con los eventos de la copia y una línea que diga desde cuándo no se sincroniza el calendario (o que aún no se ha podido sincronizar), y cuando la conexión necesita reconectarse SHALL añadir que se reconecte en Configuración. Ese aviso no SHALL contar como contenido: un día sin nada más que contar SHALL seguir sin enviarse de forma automática. Un fallo con el calendario de un usuario no SHALL impedir el briefing de los demás.

#### Scenario: Proveedor caído al construir el briefing
- **WHEN** el servidor del calendario de un usuario no responde a la hora de su briefing
- **THEN** el briefing se envía con los eventos de la copia, sus notas y recordatorios, y una línea que dice desde qué hora no se sincroniza el calendario

#### Scenario: Conexión que necesita reconectarse
- **WHEN** la conexión de un usuario está marcada para reconectar a la hora de su briefing
- **THEN** el briefing incluye los eventos de la copia y una línea que dice desde cuándo no se sincroniza y que lo reconecte en Configuración

#### Scenario: Solo el aviso
- **WHEN** a la hora elegida la copia no está al día, no tiene eventos ese día y el usuario no tiene nada más que contar
- **THEN** el briefing automático no se envía y el día cuenta como resumido

### Requirement: El briefing rescata notas dormidas
El briefing SHALL incluir una sección «Para retomar» con las notas dormidas que el sistema rescata para el usuario en ese momento (specs `redescubrimiento`, «Rescate de notas dormidas relacionadas con lo reciente»). Cada nota SHALL identificarse por su título o, si no lo tiene, por un fragmento de su texto, y SHALL decir cuánto tiempo lleva sin abrirse ni editarse y con qué nota reciente se relaciona. La sección SHALL ser la última del briefing, SHALL omitirse cuando no hay nada que rescatar y, como mucho, SHALL mostrar el número de notas que fija el sistema. Las notas rescatadas SHALL contar como contenido: un día con notas para retomar y nada más no es un día vacío. Cuando un briefing con la sección se entrega, sus notas SHALL quedar registradas como mostradas, de modo que no vuelvan a rescatarse hasta pasado el periodo que fija el sistema; un briefing que no llega a entregarse no SHALL registrarlas. Esto SHALL aplicarse igual al briefing automático y al pedido bajo demanda. Que una nota aparezca en el briefing no SHALL contar como abrirla.

#### Scenario: Notas para retomar
- **WHEN** un usuario tiene una nota dormida sobre Kubernetes relacionada con la nota sobre Helm que escribió ayer
- **THEN** el briefing incluye una sección «Para retomar» con la nota de Kubernetes, cuánto lleva sin tocarse y que se relaciona con la nota de Helm

#### Scenario: Nada que retomar
- **WHEN** ninguna nota dormida del usuario se relaciona con lo reciente
- **THEN** la sección «Para retomar» no aparece y el resto del briefing no cambia

#### Scenario: Solo notas para retomar
- **WHEN** a la hora elegida un usuario no tiene nada más que contar que notas para retomar
- **THEN** el briefing se envía con esa sección

#### Scenario: La sección va al final
- **WHEN** un briefing tiene notas para retomar y otras secciones
- **THEN** la sección «Para retomar» aparece después de todas las demás

#### Scenario: No se repiten al día siguiente
- **WHEN** un briefing entregado ayer mostró una nota para retomar que sigue dormida
- **THEN** el briefing de hoy no la vuelve a mostrar

#### Scenario: Un briefing no entregado no consume el rescate
- **WHEN** la entrega de un briefing con notas para retomar falla
- **THEN** esas notas no quedan registradas como mostradas y el siguiente intento puede volver a incluirlas

#### Scenario: Pedido bajo demanda
- **WHEN** un usuario pide su briefing y tiene notas para retomar
- **THEN** el briefing incluye la sección y, al entregarse, esas notas quedan registradas como mostradas

#### Scenario: Aparecer no es abrir
- **WHEN** una nota aparece en la sección «Para retomar»
- **THEN** sigue dormida hasta que el usuario la abra o la edite

#### Scenario: El análisis no está disponible
- **WHEN** el servicio que compara notas no responde al construir el briefing
- **THEN** el briefing se construye y se envía sin la sección «Para retomar», sin aviso, y sus notas no quedan registradas como mostradas

### Requirement: El briefing incluye los avisos de Kash
Con Kash conectado y el ajuste activado, el briefing SHALL incluir una sección de dinero con los avisos de Kash (spec `conexion-kash`) para el día local: cuentas que quedarán en negativo, cargos de hoy y mañana, presupuestos superados y subidas de precio, en ese orden y con sus importes. El ajuste SHALL estar desactivado por defecto. Sin avisos, la sección no SHALL aparecer. Si Kash no responde a tiempo o hay que reconectar, el briefing SHALL enviarse igual con una línea que lo diga.

#### Scenario: Activado
- **WHEN** un usuario con el ajuste activado tiene mañana un cargo de 340 € que deja una cuenta en negativo el día 28
- **THEN** su briefing incluye el cargo con el importe y la cuenta con esa fecha

#### Scenario: Desactivado por defecto
- **WHEN** un usuario conecta Kash y no toca el ajuste
- **THEN** su briefing no lleva ningún dato de dinero

#### Scenario: Kash no responde
- **WHEN** Kash no responde al construir un briefing que tiene recordatorios
- **THEN** el briefing se envía con los recordatorios y una línea que dice que no se ha podido consultar Kash
