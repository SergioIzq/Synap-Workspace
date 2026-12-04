## 1. Frontend (front)

- [x] 1.1 Añadir `haptic(tipo)` (port de Kash `shared/utils/haptic.ts`) con `navigator.vibrate` protegido y su test mínimo de que no falla sin soporte
- [x] 1.2 Estilos móviles globales en `styles.scss` (≤ 767px y `pointer: coarse`): hojas inferiores para `p-dialog`/`p-drawer` con asa y safe area, `:active` con leve escala, sin `tap-highlight` ni selección en botones y pestañas, `overscroll-behavior-y: contain` en el contenido y respeto a `prefers-reduced-motion`
- [x] 1.3 `MobileUxService` (port de Kash): arrastrar la cabecera para cerrar hojas, «Atrás» cierra la hoja de arriba, Intro→«Siguiente»/«Hecho» y vibración en avisos; iniciarlo desde el shell solo en `pointer: coarse`
- [x] 1.4 Hoja de acciones (D4) que escucha `ConfirmationService`: en táctil sustituye a `<p-confirmdialog>`; las llamadas existentes no cambian
- [x] 1.5 Snackbar inferior (D5) en `app.html`: recoge `MessageService` en táctil, una a la vez, acción de `key: 'action'`, deslizar para descartar, pausa al pulsar, encima de la barra de pestañas; oculta los `<p-toast>` mientras está activa
- [x] 1.6 Barra de pestañas nueva en el shell (D6): Notas, Ámbitos, «+», Asistente y Más; hoja «Más» con Recordatorios, Calendario, Configuración y Cerrar sesión; «Más» resaltada en sus secciones
- [x] 1.7 Directiva `swipeDelete` (D7) y aplicarla a la lista de notas y a la lista de tareas del ámbito, con la confirmación y el borrado de su detalle
- [x] 1.8 Arrastrar para recargar (D8): `PullToRefreshService` + indicador en el shell solo en `display-mode: standalone`; registrar la recarga en notas, tareas del ámbito, recordatorios y calendario
- [x] 1.9 Estado sin conexión (D9): servicio con `online/offline`, banner bajo la zona segura y el interceptor de errores sin aviso de red cuando el navegador está sin conexión
- [x] 1.10 Actualizar los tests afectados (shell, confirmaciones migradas, notificaciones) y `npm run build` en verde
- [ ] 1.11 Verificar en Chrome con emulación móvil (375px, táctil) cada escenario de `experiencia-movil` y de la navegación, y comprobar que el escritorio (1440px) no cambia
