# Implementación UI — React Native

## Librerías recomendadas (no reinventar componentes base)

- **React Native Paper** — Material Design 3 listo, buen soporte de theming (light/dark), accesible por defecto. Default razonable si el target es Android-first o cross-platform sin necesidad de look nativo iOS.
- **NativeWind** — Tailwind CSS en RN. Recomendado cuando el equipo ya piensa en utility classes y quiere consistencia con un design system basado en tokens (ver `design-tokens.md`) sin escribir StyleSheet repetitivo.
- **React Navigation** — estándar de facto para stack/tab/drawer navigation. No implementes navegación custom con `useState` + renderizado condicional salvo caso trivial de 2 pantallas — pierdes gestos nativos, deep linking y transiciones del sistema.
- Para look nativo iOS real (no solo Material adaptado): componentes custom sobre `Platform.select()` o librerías específicas — ten en cuenta el costo de mantenimiento de dos sets de componentes.

## Layout

- Flexbox es el modelo por defecto (`flexDirection: 'column'` es el default en RN, a diferencia de web). No asumas comportamiento CSS web sin verificar.
- Usa `SafeAreaView` / `useSafeAreaInsets` (react-native-safe-area-context) siempre — nunca hardcodees padding-top para el notch.
- `FlatList`/`FlashList` para listas, nunca `.map()` dentro de `ScrollView` para listas largas — sin virtualización, el rendimiento se degrada linealmente con el número de items.

## Estilos y tokens

- Centraliza tokens (`theme.ts` o similar) con spacing, colores, tipografía — nunca valores mágicos repetidos en cada `StyleSheet.create`.
- `useColorScheme()` para modo claro/oscuro automático; el theme debe derivarse de tokens, no duplicar estilos completos por modo.

## Estados y feedback

- `ActivityIndicator` para loading puntual; skeleton screens (ej. `react-native-skeleton-placeholder` o custom) para loading de contenido estructurado — mejor percepción de performance que un spinner genérico.
- `Pressable` sobre `TouchableOpacity` (API más flexible, soporta estados `pressed` para feedback visual sin librerías extra).

## Accesibilidad específica

- `accessibilityLabel`, `accessibilityRole`, `accessibilityHint` en todo elemento interactivo sin texto visible.
- `accessible={true}` agrupa elementos hijos como una sola unidad para el lector de pantalla cuando corresponde (ej. una card completa como un solo foco).

## Performance (afecta percepción de UX, no solo métricas técnicas)

- Evita re-renders innecesarios en listas: `React.memo` en item components, `keyExtractor` estable.
- Imágenes: `expo-image` o `react-native-fast-image` con caché — imágenes sin optimizar son la causa más común de jank percibido en listas.
