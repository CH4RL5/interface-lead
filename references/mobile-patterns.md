# Patrones de UX/UI — Mobile (iOS / Android)

## Navegación

- **≤5 secciones de primer nivel** → tab bar inferior (iOS: Tab Bar, Android: Bottom Navigation). Es el patrón con mejor descubribilidad; no lo sustituyas por hamburger menu solo porque "se ve más limpio".
- **>5 secciones o navegación secundaria** → drawer lateral (Android) o modal de "Más" (iOS) desde la tab bar.
- Navegación jerárquica dentro de una sección → stack navigation con botón "Atrás":
  - iOS: arriba-izquierda, con label de la pantalla anterior, gesto de swipe-desde-el-borde para volver.
  - Android: soporta el botón físico/gesto de sistema "Atrás" — nunca lo bloquees sin razón (ej. durante un flujo de pago sí, en navegación normal no).
- No mezcles convenciones: si el target es iOS, sigue Human Interface Guidelines; si es Android, Material Design. Si es cross-platform (React Native/Flutter), decide una identidad visual consistente y documenta las excepciones nativas obligatorias (ej. back gesture, safe areas).

## Densidad y layout

- Una sola columna de contenido principal — mobile no tiene espacio para layouts multi-columna complejos salvo tablets en landscape.
- Contenido crítico en la mitad superior del viewport (zona de pulgar difícil de alcanzar en la parte alta de pantallas grandes: prioriza acciones frecuentes en la mitad inferior).
- Respeta **safe areas** (notch, home indicator, status bar) — nunca contenido interactivo pegado al borde físico.
- Listas largas → paginación infinita o virtualización, nunca renderizar todo de una vez.

## Gestos e interacción

- Swipe horizontal en list items = acción rápida (archivar, eliminar) — debe tener confirmación o undo, nunca destructivo sin retorno.
- Pull-to-refresh en listas de contenido dinámico.
- Long-press = menú contextual/selección múltiple, nunca la única forma de acceder a una acción primaria.
- Área táctil mínima: **44×44pt (iOS)**, **48×48dp (Android)** — aplica aunque el ícono visual sea más pequeño, expande el hit-area con padding.

## Formularios

- Un campo por línea, teclado apropiado al tipo de dato (`keyboardType="numeric"`, `email-address`, etc.) — pedir esto explícitamente reduce fricción real.
- Validación inline al perder foco, no solo al enviar.
- Evita más de ~2 campos obligatorios extra en onboarding inicial; cada campo adicional baja conversión medible.

## Estados obligatorios por pantalla

Loading (skeleton, no solo spinner genérico si el contenido tiene estructura predecible), vacío (con acción sugerida, no solo "No hay datos"), error (con retry), y éxito. Si el usuario no los pide explícitamente, inclúyelos igual y dilo — es lo mismo que pedir manejo de excepciones en backend.

## Errores comunes a señalar

- Modal sobre modal (mobile no tiene espacio para apilar overlays).
- Texto truncado sin indicación (`...`) ni forma de ver el contenido completo.
- Botones primarios y secundarios con el mismo peso visual — genera ambigüedad de acción.
