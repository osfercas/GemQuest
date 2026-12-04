# GemQuest — Contexto del proyecto

Juego móvil geolocalizado: el jugador busca 7 gemas repartidas por el mapa real, caminando hasta ellas.
Stack: React Native 0.85 + Expo SDK 56 (plantilla blank-typescript, development build — no Expo Go).
Node fijado con asdf en `.tool-versions` (22.23.4).

> Este documento mezcla **estado actual** (lo que hay en el código) y **spec acordada** (lo que falta).
> Cada sección indica cuál es cuál. Planes detallados en `docs/plan-skins.md` y `docs/plan-user-management.md`.

---

## Estado actual del código (dic-2026)

### Arquitectura
- **Navegación**: React Navigation (native-stack). `RootNavigator` elige `AuthStack` (sin sesión) o `MainStack` (con sesión).
  - AuthStack: `Login`, `Register`, `ForgotPassword`
  - MainStack: `Home`, `Map`, `Victory`, `Profile`, `Settings`, `Gems`, `DevTools`
- **Auth**: Firebase Auth (`@react-native-firebase/auth`) con email/contraseña y Google Sign-In (fuerza el selector de cuenta). `src/services/auth.ts` + `src/context/AuthContext.tsx`.
- **Persistencia**: AsyncStorage, por usuario.
  - `gq:games:{uid}` — lista de partidas; `gq:state:{uid}:{gameId}` — estado de cada partida (`src/storage/gameStorage.ts`)
  - `gq:settings` — tema elegido (`src/storage/settingsStorage.ts`)
- **Temas**: `src/theme/index.ts` + `ThemeContext.tsx` (`useTheme()`, `createStyles(theme)`). Paletas con nombre, tokens de color/gradiente, imagen de splash y terminología por tema (`termGem`/`termGems`).

### Temas existentes
| Tema | id | Estética | Objetos | Splash |
|---|---|---|---|---|
| **Main Quest** | `mainQuest` | Jungla/desierto: arena, verdes oliva/camuflaje | 7 gemas SVG (forma propia cada una) | `gemquest_splash.png` |
| **Anime Mágico** (BallsQuest) | `animeMagico` | Claro y vibrante, valle/montañas | 7 esferas del dragón (1–7 estrellas) | `ballquest_splash.png` |

⚠️ Hoy **cualquier usuario puede elegir Anime Mágico** desde Settings. Decisión: debe quedar bloqueado detrás de un logro (ver Progresión).

### Mapa
- `react-native-maps` con **Google Maps** en Android, con `customMapStyle` según el tema (arena para Main Quest, claro para Anime Mágico).
- OpenStreetMap (Overpass) se usa solo para **ajustar cada gema al nodo transitable más cercano** al generar la partida.
- Radio de recogida: 20 m. Reubicaciones de gema por partida: máximo 3 (desde el tooltip de la gema).

### Pantallas
| Pantalla | Estado | Notas |
|---|---|---|
| Splash | ✅ | Ilustración por tema a pantalla completa + spinner (`AppSplash`) |
| Login / Registro / Recuperar contraseña | ✅ | Fondo por tema, gemas flotando, botón Google |
| Home | ✅ | Header (DevTools · Settings · Perfil), HeroCard, partida activa, historial de partidas terminadas, asistente de nueva partida (nombre + radio 500 m / 1 / 2 / 5 km) |
| Mapa | ✅ | HUD con las 7 gemas, marcadores, tooltip con reubicación, toast al recoger |
| Victoria | ✅ | Resumen de la partida completada |
| Gems | ✅ | Galería de las 7 gemas/esferas del tema activo |
| Settings ("Apariencia") | ✅ | Selector de tema, enlace a Gems, preview del splash. Accesible para todos |
| DevTools | ✅ | Partidas, seed de partida terminada, inspector/borrado de AsyncStorage. ⚠️ Accesible para todos (no está limitado a `__DEV__`) |
| Perfil | 🟡 | Solo datos del usuario + cerrar sesión. Faltan estadísticas, editar perfil, avatar con iniciales |

### Diferencias con el diseño original aprobado
- **Home/Mapa**: el diseño aprobado era una sola pantalla con HUD, tarjeta de "gema más cercana" y nav inferior (Mapa, Logros, FAB de localización, Partidas, Perfil). Hoy Home (lista de partidas) y Mapa son pantallas separadas, sin nav inferior ni tarjeta de gema más cercana.
- **Mapa**: el diseño hablaba de OSM oscuro; se usa Google Maps con estilo por tema.
- **Splash**: el diseño era fondo de jungla con 7 gemas flotando; hoy es una ilustración completa por tema.
- **Icono**: el diseño era la "Q" de Cinzel Decorative con esmeralda; hoy el icono/favicon/adaptive icon se generan desde la ilustración del splash.

---

## Sistema de diseño

- Tipografías (fijas en todos los temas): Cinzel Decorative (títulos), Cinzel (subtítulos/botones), Nunito (cuerpo/inputs)
- Colores: definidos por tema en `src/theme/index.ts` — no hardcodear colores en pantallas.
- Paleta original "oscura y dorada" (`#080B14`, `#E8DDB5`, `#FFD700`/`#C8860A`) fue sustituida por Main Quest.
- Tagline: "7 gems. 1 map. Your legend begins here." (los assets finales van en inglés)

### Las 7 gemas
| Gema | Color |
|---|---|
| Rubí | `#FF6B6B` |
| Diamante | blanco/plateado (NO amarillo), p. ej. `#E6ECF2` |
| Esmeralda | `#6BCB77` |
| Zafiro | `#4D96FF` |
| Amatista | `#C77DFF` |
| Ámbar | `#FF9F1C` |
| Aguamarina | `#00D2FF` |

---

## Pendiente (spec acordada)

### Roles de usuario — decidido, sin implementar
- Roles: **admin**, **gamer** (posibles más en el futuro).
- El **admin** accede a Settings y puede **activar/ver todas las features**, incluidas las bloqueadas por logros (p. ej. BallsQuest/Anime Mágico).
- El **gamer** solo ve lo que ha desbloqueado.
- Por definir: dónde se guarda el rol (Firebase custom claims, Firestore o lista de UIDs), qué parte de Settings ve el gamer, y si DevTools pasa a ser solo para admin.

### Onboarding
Carrusel deslizable con puntos de progreso y botón "Saltar" (excepto en el permiso de ubicación).

1. **Bienvenida / premisa**: "7 gemas se han dispersado por el mundo real. Encuéntralas."
2. **Cómo se juega**: las gemas aparecen en el mapa, caminas hasta ellas y las recoges al estar cerca.
3. **Tu leyenda crece**: los logros desbloquean funcionalidades:
   - Nuevas gemas
   - Más reubicaciones (volver a repartir gemas)
   - Más distancia de juego (área de búsqueda mayor)
   - Elemento secreto bloqueado: silueta con candado, "???" — teaser de **BallsQuest** sin revelarlo
4. **Permiso de ubicación**: explicar por qué antes del diálogo del sistema. No se puede saltar.
5. **Notificaciones** (opcional): p. ej. aviso de gema cercana.
6. **Elegir área de juego**: radio alrededor de la posición o zona del mapa (versión simple de la pantalla de configuración).
7. **¡Empieza la aventura!**: botón dorado → Home/Mapa.

### Progresión / logros
- Conseguir logros desbloquea: nuevas gemas, más reubicaciones (hoy fijo en 3), más distancia de juego (hoy 500 m–5 km).
- Un logro especial desbloquea **BallsQuest** (tema Anime Mágico). **Decidido: queda bloqueado** hasta conseguir el logro (salvo para admin).
- Pantalla de Logros: cada logro con lo que desbloquea; el especial permanece oculto hasta conseguirlo.

### Otras pantallas pendientes
- **Perfil completo**: estadísticas (partidas, gemas, tiempo de juego) derivadas de las partidas guardadas; actualizar stats al completar partida.
- **Configuración de área de juego** (pantalla propia; hoy solo el radio del asistente de nueva partida).

---

## Icono (diseño original)

Compartido por GemQuest y BallsQuest: letra "Q" de Cinzel Decorative en rojo con una esmeralda oval verde en el hueco de la Q, cola de la Q acortada, centrado, fondo degradado nocturno. (No implementado; ver Diferencias.)
