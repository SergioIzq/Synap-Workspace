## Context

Estado actual del `front` (ver proposal.md para el porqué):

- `core/layout/app-shell.component.ts` pinta a la vez panel lateral y barra inferior y el CSS elige a 768px. La barra inferior tiene seis enlaces (`allNav`) y no hay «Cerrar sesión» en móvil fuera de Configuración.
- `app.html` monta `<p-toast>` arriba (normal y `key="action"` con botón de acción, que usa `NotificationService.action()`) y un `<p-confirmdialog>` centrado. Las páginas confirman con `ConfirmationService.confirm()`.
- Ya existen: safe areas en cabecera y barra, `100dvh`, inputs a 16px en móvil, `AppUpdateService` y el sonido de la checklist (preferencia por dispositivo en Configuración > Apariencia).
- No hay gestos, ni manejo de «Atrás», ni estado de conexión, ni vibración.

Kash-Frontend ya implementa todo esto y es la referencia: `layout/service/mobile-ux.service.ts`, `layout/service/pull-to-refresh.service.ts`, `layout/component/app.pull-to-refresh.ts`, `layout/component/app.tabbar.ts`, `shared/directives/swipe-eliminar.directive.ts`, `shared/components/avisos/{hoja-acciones,snackbar,sin-conexion}.component.ts`, `core/services/aviso.service.ts`, `shared/utils/haptic.ts` y `assets/layout/_mobile.scss`.

## Goals / Non-Goals

**Goals:**
- Portar las piezas de Kash adaptándolas a Synap (prefijo `synap-`, tokens `--synap-*`, inglés en nombres de código donde Synap ya lo usa, comentarios en español), sin reescribirlas desde cero.
- Que las páginas existentes no cambien su código para beneficiarse: hojas, snackbar, confirmaciones, teclado y vibración se enganchan de forma global.

**Non-Goals:**
- Sustituir PrimeNG ni reescribir los diálogos existentes.
- Gestos más allá de los de la spec (deslizar entre pestañas, menú contextual largo…).

## Decisions

**D1. Detección por capacidad, no por ancho, salvo el layout.** Comportamientos táctiles (gestos, snackbar, hoja de acciones, teclado, vibración) se activan con `matchMedia('(pointer: coarse)')`; la presentación (hojas inferiores, barra de pestañas) va por CSS a `max-width: 767px`, el mismo corte que ya usa el shell. Arrastrar para recargar exige además `(display-mode: standalone)`. *Alternativa:* todo por ancho → una tablet táctil apaisada perdería los gestos; un portátil estrecho con ratón los ganaría sin sentido.

**D2. Un servicio global `MobileUxService` iniciado desde el shell**, como en Kash: listeners en `document` para arrastrar hojas (`.p-dialog`, `.p-drawer`, `.synap-hoja`), «Atrás» (una entrada de `history.pushState` por hoja abierta, sincronizada con un `MutationObserver`) y Intro→«Siguiente» (`enterkeyhint`). Vibración suscrita a `MessageService.messageObserver`. *Alternativa:* directivas en cada diálogo → obliga a tocar todas las páginas y se olvida en las nuevas.

**D3. Hojas inferiores solo con CSS** (`styles.scss`, bloque móvil): la máscara de `p-dialog` alinea abajo, el diálogo a todo el ancho con radio superior, asa con `::before` en la cabecera y `padding-bottom: env(safe-area-inset-bottom)`. Se copia el bloque de `_mobile.scss` de Kash.

**D4. Confirmaciones: la hoja de acciones escucha `ConfirmationService.requireConfirmation$`.** Es API pública de PrimeNG: en táctil `app.html` monta `ActionSheetComponent` en lugar de `<p-confirmdialog>`, y las páginas siguen llamando a `ConfirmationService.confirm()` sin cambios. Lo destructivo se deduce de `acceptButtonProps.severity === 'danger'` o de `acceptButtonStyleClass`. *Alternativa descartada:* un `ConfirmService` propio → obligaba a migrar 13 llamadas y sus tests sin ganar nada.

**D5. Snackbar que recoge `MessageService`.** `SnackbarComponent` en `app.html` escucha `messageObserver` en táctil, muestra uno a la vez y pone la clase `synap-avisos-nativos` en `<html>` para ocultar los `<p-toast>`. Los avisos con `key: 'action'` traen `data.onAction/actionLabel` y la snackbar pinta el botón. Así `NotificationService` no cambia.

**D6. Barra de pestañas: Notas, Ámbitos, «+», Asistente, Más.** Son las secciones de uso diario en Synap; Recordatorios, Calendario y Configuración pasan a la hoja «Más» (reutiliza la hoja de acciones de D4 con una lista de enlaces) junto a «Cerrar sesión», que hoy no tiene acceso directo en móvil. El «+» navega a `/app/notes?compose=1`, igual que el atajo «n». *Alternativa considerada:* mantener seis pestañas → menos de 60px por pestaña a 360px y etiquetas cortadas.

**D7. Deslizar para borrar como directiva `swipeDelete`** (port de `swipe-eliminar.directive.ts`) que solo emite un evento; la página llama a la misma confirmación y al mismo borrado que su detalle (`NotesStore`, `AreaTasksStore`). Se aplica en la lista de notas y en la lista de tareas del ámbito.

**D8. Arrastrar para recargar con `PullToRefreshService`**: la página activa registra su función de recarga (notas, tareas del ámbito, recordatorios, calendario) al iniciarse y la retira al destruirse; sin registro, el gesto no se ofrece. `overscroll-behavior-y: contain` en `.content` evita el rebote/recarga nativa dentro de la app instalada.

**D9. Sin conexión.** `ConnectionService` con señal de `navigator.onLine` + eventos `online/offline`; `SinConexionComponent` pinta el banner y el interceptor de errores existente omite el aviso cuando el fallo es de red y `!navigator.onLine`.

**D10. Vibración sin preferencia propia.** `haptic(tipo)` con `navigator.vibrate` protegido; iOS no lo soporta y no falla. No se añade interruptor en Configuración: son pulsos de 10-30 ms ligados a acciones del usuario. Si se pide, se añade junto a «Sonido al completar».

## Risks / Trade-offs

- [Gestos de arrastre interfieren con el scroll interno de la hoja] → el arrastre solo empieza en la cabecera, nunca en el cuerpo ni en sus botones.
- [El historial acumula entradas si se navega con una hoja abierta] → se resetea el contador en `NavigationStart`; queda a lo sumo un «Atrás» sin efecto (mismo límite aceptado en Kash).
- [`enterkeyhint` global choca con formularios que ya gestionan Intro (composer, chat del Asistente)] → se respeta cualquier `enterkeyhint` puesto en la plantilla y los `textarea` no se tocan.
- [Ocultar `<p-toast>` en táctil oculta avisos con plantilla propia] → la snackbar cubre los dos tipos que existen (normal y `action`); el resto de `key` no existe hoy.
- [Cambios CSS globales sobre PrimeNG] → acotados a `@media (max-width: 767px)` y comprobados en Chrome con emulación móvil y en un dispositivo real instalado.

## Migration Plan

Solo front, sin datos ni API. Se despliega con la PR `develop → main` habitual; rollback revirtiendo la PR.
