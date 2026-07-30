# Implementación UI — Flutter

## Widgets base: Material vs Cupertino

- `MaterialApp` + widgets Material (`Scaffold`, `AppBar`, `BottomNavigationBar`) → default correcto para Android y cross-platform sin diferenciación por SO.
- `CupertinoApp` + widgets Cupertino (`CupertinoNavigationBar`, `CupertinoTabScaffold`) → cuando el target es iOS y se espera look nativo real.
- Para apps cross-platform que sí deben verse nativas en cada SO: `Platform.isIOS` / `adaptive widgets` de Flutter (ej. `Switch.adaptive()`, `NavigationBar` con comportamiento por plataforma) en vez de mantener dos árboles de widgets completos duplicados.
- No mezcles Cupertino y Material en la misma pantalla sin justificación — inconsistencia visual inmediata y notoria.

## Theming

- Define `ThemeData` centralizado (`colorScheme`, `textTheme`, `elevation`) — nunca `Container(color: Color(0xFF...))` hardcodeado repetido; usa `Theme.of(context).colorScheme.primary`.
- `ColorScheme.fromSeed()` (Material 3) genera una paleta accesible automáticamente a partir de un color semilla — buen punto de partida, pero valida el contraste resultante igual (ver `accessibility.md`), no asumas que "Material 3 ya lo garantiza" en todos los casos de uso custom.
- Soporta `ThemeMode.system` con `darkTheme` definido explícitamente, no solo invirtiendo colores del light theme.

## Layout

- `Column`/`Row` con `MainAxisSize`/`Expanded`/`Flexible` — errores comunes de overflow (`RenderFlex overflowed`) casi siempre indican falta de `Expanded` o de `SingleChildScrollView` cuando el contenido puede exceder el viewport.
- `LayoutBuilder` o `MediaQuery.of(context).size` para layouts responsivos entre mobile y desktop/web si el mismo código sirve a ambos targets (Flutter multiplataforma real).
- `SafeArea` widget para respetar notch/status bar, equivalente al `SafeAreaView` de RN.

## Listas y performance

- `ListView.builder` (o `.separated`) para listas largas — virtualización automática, nunca `ListView(children: [...])` con una lista generada dinámicamente de tamaño no acotado.
- `const` constructors en widgets que no cambian — reduce rebuilds, impacto directo en fluidez percibida.

## Estados y feedback

- `CircularProgressIndicator` para loading puntual; `Shimmer` package o `AnimatedContainer` custom para skeleton screens.
- Manejo de estado: `Riverpod` o `Bloc` para apps con estados de UI no triviales (loading/error/data por pantalla) — evita `setState` disperso sin estructura una vez la app crece más allá de un prototipo.

## Accesibilidad específica

- `Semantics` widget explícito cuando el widget custom no expone label automáticamente (ej. íconos custom, gestos custom).
- `tooltip` en `IconButton` — se usa tanto como hint visual en desktop/web (hover) como label para lectores de pantalla.
- Verifica tamaños táctiles con `MediaQuery` — widgets Material ya cumplen 48dp por defecto, pero widgets custom (`GestureDetector` envolviendo un ícono pequeño) no lo garantizan automáticamente.
