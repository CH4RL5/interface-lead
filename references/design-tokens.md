# Design Tokens — Base compartida Mobile/Desktop

Usa estos valores como default cuando el usuario no tenga un design system propio. Si ya tiene tokens definidos (Figma, theme file), úsalos a ellos, no estos.

## Spacing (grid de 4px/8px)

Escala: `4, 8, 12, 16, 24, 32, 48, 64` (px o dp). Nunca uses valores arbitrarios como `13px` o `22px` — rompe el ritmo visual y es más difícil de mantener.

- Padding interno de componentes pequeños (chip, botón compacto): 8–12
- Padding interno de cards/contenedores: 16–24
- Separación entre secciones: 32–48
- Márgenes de pantalla mobile: 16 (mínimo), 24 en tablets
- Márgenes de pantalla desktop: 24–32, con max-width de contenido ~1200–1440px (evita líneas de texto de 2000px de ancho)

## Tipografía

Escala modular (ratio ~1.25):

| Rol | Mobile | Desktop |
|---|---|---|
| Display/H1 | 28–32 | 32–40 |
| H2 | 22–24 | 24–28 |
| H3 | 18–20 | 20–22 |
| Body | 15–16 | 14–16 |
| Caption/label | 12–13 | 12–13 |

- Line-height: 1.4–1.5 para body, 1.2–1.3 para headings.
- Nunca body text por debajo de 12px real — problema de accesibilidad, no solo de estilo.
- Fuente del sistema por defecto: San Francisco (iOS/macOS), Roboto (Android), Segoe UI (Windows). No cargues fuentes custom sin justificar el costo de carga/licencia.

## Color

- Define como mínimo: `primary`, `secondary`, `background`, `surface`, `error`, `warning`, `success`, `on-primary` (texto sobre primary), `on-surface`.
- Contraste mínimo WCAG AA: 4.5:1 texto normal, 3:1 texto grande (≥18px o ≥14px bold) y componentes UI. Ver `accessibility.md`.
- Soporta modo claro/oscuro desde el diseño, no como añadido posterior — invertir superficies, no solo invertir colores de texto.

## Elevación / profundidad

- Mobile (Material): niveles 0/1/3/6/8/12dp con sombra correspondiente.
- iOS: evita sombras pesadas; usa blur/transparencia (vibrancy) y jerarquía por capas planas.
- Desktop: elevación más sutil; usar bordes de 1px + sombra ligera es más idiomático que sombras pronunciadas tipo mobile.

## Radios de borde

- Botones/inputs: 8–12px mobile, 4–8px desktop (desktop tiende a ser menos redondeado).
- Cards: 12–16px.
- Full-round solo en elementos circulares (avatares, FABs).

## Iconografía

- Tamaño estándar: 24×24 (mobile), 16–20×20 (desktop, más denso).
- Un solo set de iconos por proyecto (no mezclar Material Icons con Feather/Lucide en la misma app).
