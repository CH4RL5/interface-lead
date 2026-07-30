# Patrones de UX/UI — Desktop (Windows / macOS / Linux)

## Navegación

- Sidebar persistente para navegación primaria (no tab bar inferior — patrón mobile, se ve fuera de lugar en desktop).
- Menú superior (menu bar) para acciones globales de aplicación en apps nativas (File/Edit/View...) — Electron/Tauri pueden mapear esto al menú nativo del SO, no reinventarlo dentro de la ventana salvo apps muy simplificadas.
- Multi-panel/multi-columna es válido y esperado (ej. lista + detalle lado a lado) — a diferencia de mobile, el ancho sobra, úsalo para reducir navegación, no para estirar una columna única.
- Breadcrumbs para jerarquías profundas en vez de solo botón "Atrás".

## Densidad y layout

- Mayor densidad de información que mobile: filas de tabla más compactas, más columnas visibles, menos padding relativo.
- Layouts responsivos por breakpoints de ventana (la ventana se redimensiona, a diferencia de mobile con viewport fijo por dispositivo) — define comportamiento mínimo de ventana (min-width) y qué colapsa primero.
- Contenido con max-width en pantallas anchas — texto de lectura no debe ocupar 100% de un monitor ultrawide.

## Interacción específica de desktop (sin equivalente mobile directo)

- **Hover states** obligatorios en elementos interactivos (botones, filas de tabla, links) — mobile no tiene hover, desktop sí y su ausencia se siente roto.
- **Atajos de teclado** para acciones frecuentes (Ctrl/Cmd+S, Ctrl/Cmd+F, Esc para cerrar modal) — documentarlos visualmente (tooltip con el shortcut) mejora descubribilidad.
- **Menús contextuales** con click derecho — no reemplaces esto por un botón "..." salvo que también ofrezcas el right-click.
- **Drag and drop** con feedback visual claro (ghost element, drop zones resaltadas) cuando aplique (reordenar, subir archivos).
- Selección múltiple con Shift/Ctrl+click en listas y tablas.
- Tooltips en hover para íconos sin label — en mobile esto no existe (no hay hover), así que si el diseño es cross-platform necesitas un fallback (long-press o label visible).

## Ventanas y estados de la app

- Define comportamiento de resize: qué es fijo, qué escala, qué se oculta bajo un breakpoint mínimo.
- Estados de ventana (maximizada, minimizada, múltiples ventanas) si la app lo soporta — en Electron/Tauri decide explícitamente si es single-window o multi-window.
- Diálogos modales bloquean la ventana; usa panels/sheets no bloqueantes para tareas secundarias que el usuario pueda posponer.

## Errores comunes a señalar

- Botones táctiles gigantes heredados de un diseño mobile-first sin adaptar densidad — desperdicia espacio y se ve infantil en desktop.
- Ausencia de estados hover/focus visibles (accesibilidad de teclado, ver `accessibility.md`).
- Reimplementar scroll nativo con JS custom sin necesidad — rompe atajos de teclado y scroll con rueda del SO.
- Un solo botón de acción primaria enorme centrado, patrón mobile, cuando desktop permite (y el usuario espera) una toolbar con varias acciones accesibles sin navegar.
