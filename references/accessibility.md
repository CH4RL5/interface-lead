# Accesibilidad — Checklist WCAG 2.2 AA aplicada a UI

Trátala como security-by-design: no es un "nice to have" al final, es un requisito de diseño desde el primer wireframe.

## Contraste de color

- Texto normal: mínimo **4.5:1** contra el fondo.
- Texto grande (≥18px normal o ≥14px bold): mínimo **3:1**.
- Componentes UI no textuales (bordes de input, íconos funcionales, estado de foco): mínimo **3:1**.
- No uses el color como único indicador de estado (error/éxito) — acompaña con ícono o texto. Un usuario con daltonismo no debe depender solo del rojo/verde.

## Tamaños táctiles y objetivos de click

- Mobile: 44×44pt (iOS) / 48×48dp (Android) mínimo, incluso si el ícono visual es más pequeño.
- Desktop: objetivos de click más pequeños son aceptables (mouse es preciso) pero mantén separación mínima de 8px entre elementos clickeables para evitar mis-clicks.

## Navegación por teclado (crítico en desktop, relevante en mobile con teclados externos/switch control)

- Todo elemento interactivo debe ser alcanzable con Tab, en un orden lógico (izquierda-derecha, arriba-abajo, o el orden de lectura natural).
- Estado de foco **visible** siempre (outline o equivalente) — nunca `outline: none` sin un reemplazo visual igual de claro.
- Modales deben atrapar el foco dentro de sí mismos (focus trap) y devolverlo al elemento que los abrió al cerrar.
- Esc cierra modales/overlays.

## Lectores de pantalla (VoiceOver, TalkBack, NVDA/JAWS)

- Todo ícono sin texto visible necesita label accesible (`accessibilityLabel` en RN, `Semantics`/`tooltip` en Flutter, `aria-label` en HTML).
- Imágenes decorativas marcadas como tales (no las anuncia el lector); imágenes informativas con alt text descriptivo.
- Inputs de formulario asociados a su label (no solo placeholder — el placeholder desaparece al escribir y muchos lectores no lo tratan como label).
- Anuncia cambios de estado dinámicos (mensajes de error, contenido cargado) vía regiones live (`aria-live`, `accessibilityLiveRegion`).

## Texto y contenido

- Nunca bloquees el zoom/escalado de texto del sistema salvo razón justificada y documentada.
- Line-height mínimo 1.4 para body text — mejora legibilidad para dislexia y baja visión.
- Evita justificar texto (genera espaciados irregulares difíciles de leer); alineación izquierda por defecto.

## Movimiento y animación

- Respeta `prefers-reduced-motion` / configuración de accesibilidad del SO — ofrece alternativa sin animación para transiciones grandes.
- Nada debe parpadear más de 3 veces por segundo (riesgo de crisis fotosensible) — límite duro, no opcional.

## Checklist rápido antes de entregar un diseño

1. ¿Todo texto pasa contraste AA contra su fondo real (no el fondo "de ejemplo")?
2. ¿Cada acción es alcanzable sin mouse (desktop) y con área táctil suficiente (mobile)?
3. ¿Cada ícono funcional tiene label accesible?
4. ¿El estado de foco es visible en todos los elementos interactivos?
5. ¿Los estados de error/éxito no dependen solo del color?
