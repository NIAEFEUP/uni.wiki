> **Read this before touching `Theme.of(context)`.**  
> Every color in the app flows through the theme. Hard-coding hex values breaks both light and dark mode and makes future rebrands painful. Follow the semantic roles below.

## Color tokens — semantic roles

All color tokens live in `Theme.of(context).colorScheme`. The exception is `disabledColor`, which is on `ThemeData` directly (see below).

---

### Gradients — `primary` · `onPrimary`

| Token | Light | Dark |
|---|---|---|
| Token | Light | Dark |
|---|---|---|
| `primary` | !['''#660910'''](https://placehold.co/15x15/660910/660910.png) `#660910` | !['''#2F0A0C'''](https://placehold.co/15x15/2F0A0C/2F0A0C.png) `#2F0A0C` |
| `onPrimary` | !['''#280709'''](https://placehold.co/15x15/280709/280709.png) `#280709` | !['''#3C0306'''](https://placehold.co/15x15/3C0306/3C0306.png) `#3C0306` |

**Reserved exclusively for gradients** — hero backgrounds, onboarding visuals, decorative banners. `primary` is the start stop and `onPrimary` is the end stop. Do not use these for interactive elements, text, or surfaces.

```dart
// ✅ correct
BoxDecoration(
  gradient: LinearGradient(
    colors: [
      colorScheme.primary,
      colorScheme.onPrimary,
    ],
  ),
)

// ❌ wrong — don't use primary as a button or container color
Container(color: colorScheme.primary)
```

---

### Cards & containers — `secondary` · `onSecondary` · `onSecondaryFixed`

| Token | Light | Dark | Role |
|---|---|---|---|
| Token | Light | Dark | Role |
|---|---|---|---|
| `secondary` | !['''#FFF5F3'''](https://placehold.co/15x15/FFF5F3/FFF5F3.png) `#FFF5F3` | !['''#2F1313'''](https://placehold.co/15x15/2F1313/2F1313.png) `#2F1313` | Card / container background fill |
| `onSecondary` | !['''#660910'''](https://placehold.co/15x15/660910/660910.png) `#660910` | !['''#E5C8C7'''](https://placehold.co/15x15/E5C8C7/E5C8C7.png) `#E5C8C7` | Text and icons on top of a `secondary` surface |
| `onSecondaryFixed` | !['''#B14D54'''](https://placehold.co/15x15/B14D54/B14D54.png) `#B14D54` @ 15% α | !['''#250103'''](https://placehold.co/15x15/250103/250103.png) `#250103` | Subtle decorative details, dividers, tinted accents inside a card |

`onSecondaryFixed` already carries low alpha, so it works as a translucent layer on any `secondary` background — do not stack additional `.withOpacity()` on top of it.

```dart
// ✅ correct
Container(
  color: colorScheme.secondary,
  child: Text(
    'Course name',
    style: textTheme.titleLarge?.copyWith(color: colorScheme.onSecondary),
  ),
)

// Subtle detail layer inside a card
Container(
  color: colorScheme.onSecondaryFixed, // already translucent
)
```

---

### Navigation bar — `tertiary` · `onTertiary`

| Token | Light | Dark | Role |
|---|---|---|---|
| Token | Light | Dark | Role |
|---|---|---|---|
| `tertiary` | !['''#660910'''](https://placehold.co/15x15/660910/660910.png) `#660910` | !['''#2F0A0C'''](https://placehold.co/15x15/2F0A0C/2F0A0C.png) `#2F0A0C` | Nav bar background |
| `onTertiary` | !['''#B14D54'''](https://placehold.co/15x15/B14D54/B14D54.png) `#B14D54` @ 15% α | !['''#3C0306'''](https://placehold.co/15x15/3C0306/3C0306.png) `#3C0306` | Indicator pills, active-state highlights, icon tint layers inside the bar |

**Exclusively for the bottom navigation bar.** Both modes intentionally keep the nav bar dark and visually distinct from the page content beneath it. `onTertiary` is used for indicator pills and active-state highlights inside the bar — not for primary icon color or text (use `onSurfaceVariant` for those).

> ⚠️ **Do not reuse `tertiary` or `onTertiary` outside the nav bar.** If a future component needs a dark container, derive a new token — don't alias these.

---

### Page background — `surface`

| Token | Light | Dark |
|---|---|---|
| Token | Light | Dark |
|---|---|---|
| `surface` | !['''#FFFFFF'''](https://placehold.co/15x15/FFFFFF/FFFFFF.png) `#FFFFFF` | !['''#0F0607'''](https://placehold.co/15x15/0F0607/0F0607.png) `#0F0607` |

The base background color for every `Scaffold` body. Always set `backgroundColor: colorScheme.surface` on top-level page widgets. Do not use `secondary` or any card color as the page background.

```dart
// ✅ correct
Scaffold(
  backgroundColor: colorScheme.surface,
  body: ...,
)
```

---

### Light text on dark surfaces — `onSurfaceVariant`

| Token | Light | Dark |
|---|---|---|
| Token | Light | Dark |
|---|---|---|
| `onSurfaceVariant` | !['''#FFF5F3'''](https://placehold.co/15x15/FFF5F3/FFF5F3.png) `#FFF5F3` | !['''#E5C8C7'''](https://placehold.co/15x15/E5C8C7/E5C8C7.png) `#E5C8C7` |

Use for **any text or icon placed on top of a dark-tinted surface** — gradient backgrounds (`primary`/`onPrimary`) and the navigation bar (`tertiary`). In both light and dark mode these surfaces are inherently dark, so this token always resolves to a light, legible value.

> **This is the most commonly misused token.** Developers often leave default text theme colors in place when building gradient sections or nav bar labels, producing invisible text in dark mode. Always switch to `onSurfaceVariant` when your parent container uses `primary`, `onPrimary`, `tertiary`, or `onTertiary`.

```dart
// ✅ correct — text on a gradient hero
Text(
  'Bem-vindo',
  style: textTheme.displayLarge?.copyWith(
    color: colorScheme.onSurfaceVariant,
  ),
)

// ❌ wrong — default text color is invisible on dark gradient
Text('Bem-vindo', style: textTheme.displayLarge)
```

---

### Drop shadow — `shadow`

| Token | Light | Dark |
|---|---|---|
| Token | Light | Dark |
|---|---|---|
| `shadow` | !['''#660910'''](https://placehold.co/15x15/660910/660910.png) `#660910` @ ~14% α | !['''#E5C8C7'''](https://placehold.co/15x15/E5C8C7/E5C8C7.png) `#E5C8C7` @ 3% α |

Pass `colorScheme.shadow` into any `BoxShadow` color. **The alpha is already baked into the token — do not apply additional opacity on top of it.** In dark mode this resolves to a near-invisible value; dark UIs rely on elevation and borders rather than shadows.

```dart
// ✅ correct
BoxDecoration(
  boxShadow: [
    BoxShadow(
      color: colorScheme.shadow,
      blurRadius: 12,
      offset: Offset(0, 4),
    ),
  ],
)

// ❌ wrong — double-alpha makes the shadow invisible
BoxShadow(color: colorScheme.shadow.withOpacity(0.5), ...)
```

---

### Disabled state & loading shimmers — `disabledColor`

| Token | Light | Dark |
|---|---|---|
| Token | Light | Dark |
|---|---|---|
| `disabledColor` | !['''#E0E0E0'''](https://placehold.co/15x15/E0E0E0/E0E0E0.png) `#E0E0E0` | !['''#614D4F'''](https://placehold.co/15x15/614D4F/614D4F.png) `#614D4F` |

Two uses: **disabled interactive elements** (buttons, inputs, toggles) and **loading shimmer placeholders**. Note this is on `ThemeData` directly, not on `colorScheme`.

```dart
// ✅ correct access path
final shimmerBase = Theme.of(context).disabledColor;

// ❌ wrong — disabledColor is not on colorScheme
Theme.of(context).colorScheme.disabledColor // does not exist
```

---

## Typography scale

The app uses a five-level scale, each with three size variants. Weight is the differentiator within a level — `Large` is always `w500`, while `Medium` and `Small` are regular weight. Colors are theme-aware and should not be overridden inline unless your surface requires it (see `onSurfaceVariant` above).

| Token | Size | Typical use |
|---|---|---|
| `display{Large\|Medium\|Small}` | 28px | Full-screen hero text, splash titles |
| `headline{Large\|Medium\|Small}` | 20px | Page headings, section titles |
| `title{Large\|Medium\|Small}` | 16px | Card titles, list item primary text |
| `body{Large\|Medium\|Small}` | 12px | Body copy, descriptions, list subtitles |
| `label{Large\|Medium\|Small}` | 9px | Badges, timestamps, captions, tags |

`*Large` = `FontWeight.w500` · `*Medium` and `*Small` = `FontWeight.normal`

```dart
// ✅ correct — always consume from theme
Text(
  'Horário',
  style: Theme.of(context).textTheme.headlineLarge,
)

// Override color only when on a dark surface
Text(
  'Bem-vindo',
  style: Theme.of(context).textTheme.bodyMedium?.copyWith(
    color: colorScheme.onSurfaceVariant,
  ),
)

// ❌ wrong — never hard-code font size or color
Text('Horário', style: TextStyle(fontSize: 20, color: Color(0xFF660910)))
```

---

## Badge & schedule colors

`BadgeColors` in `theme.dart` provides fixed semantic colors for schedule slots and exam types. These are **not theme-aware** — they represent event categories and must remain recognizable regardless of light/dark mode. Do not put them through `colorScheme`.

### Schedule types

| Constant | Color | Type |
|---|---|---|
| Constant | Color | Type |
|---|---|---|
| `BadgeColors.t` | !['''#FBC11F'''](https://placehold.co/15x15/FBC11F/FBC11F.png) `#FBC11F` | Teórica (T) |
| `BadgeColors.tp` | !['''#D3944C'''](https://placehold.co/15x15/D3944C/D3944C.png) `#D3944C` | Teórico-Prática (TP) |
| `BadgeColors.p` | !['''#AB4D39'''](https://placehold.co/15x15/AB4D39/AB4D39.png) `#AB4D39` | Prática (P) |
| `BadgeColors.pl` | !['''#769C87'''](https://placehold.co/15x15/769C87/769C87.png) `#769C87` | Prática Laboratorial (PL) |
| `BadgeColors.ot` | !['''#7CA5B8'''](https://placehold.co/15x15/7CA5B8/7CA5B8.png) `#7CA5B8` | Orientação Tutorial (OT) |
| `BadgeColors.tc` | !['''#CDBEB1'''](https://placehold.co/15x15/CDBEB1/CDBEB1.png) `#CDBEB1` | Trabalho de Campo (TC) |
| `BadgeColors.s` | !['''#917C9B'''](https://placehold.co/15x15/917C9B/917C9B.png) `#917C9B` | Seminário (S) |

### Exam types

| Constant | Color | Type |
|---|---|---|
| Constant | Color | Type |
|---|---|---|
| `BadgeColors.mt` | !['''#7CA5B8'''](https://placehold.co/15x15/7CA5B8/7CA5B8.png) `#7CA5B8` | Mini-teste (MT) |
| `BadgeColors.en` | !['''#769C87'''](https://placehold.co/15x15/769C87/769C87.png) `#769C87` | Exame Normal (EN) |
| `BadgeColors.er` | !['''#AB4D39'''](https://placehold.co/15x15/AB4D39/AB4D39.png) `#AB4D39` | Exame de Recurso (ER) |
| `BadgeColors.ee` | !['''#FBC11F'''](https://placehold.co/15x15/FBC11F/FBC11F.png) `#FBC11F` | Época Especial (EE) |

```dart
// ✅ correct
Container(
  color: BadgeColors.t,
  child: Text('T', style: textTheme.labelLarge),
)

// ❌ wrong — don't route these through colorScheme or theme
Container(color: colorScheme.primary) // not the same thing
```

---

## System overlay styles

`AppSystemOverlayStyles.base` sets the system navigation bar to fully transparent with no contrast enforcement or divider. Apply it at the root `AnnotatedRegion` or on individual routes that need to control the overlay. **Never configure system bar colors inline** — always use this constant so behavior stays consistent.

```dart
// ✅ correct
AnnotatedRegion<SystemUiOverlayStyle>(
  value: AppSystemOverlayStyles.base,
  child: Scaffold(...),
)

// If a specific screen needs light status bar icons (e.g. on a gradient hero)
AnnotatedRegion<SystemUiOverlayStyle>(
  value: AppSystemOverlayStyles.base.copyWith(
    statusBarIconBrightness: Brightness.light,
  ),
  child: Scaffold(...),
)

// ❌ wrong — don't create new SystemUiOverlayStyle from scratch
SystemUiOverlayStyle(systemNavigationBarColor: Colors.transparent, ...)
```

---

## Do's and don'ts

### ✅ Do

- Always access colors through `Theme.of(context).colorScheme.*` or `Theme.of(context).disabledColor`.
- Use `onSurfaceVariant` for all text and icons placed on gradient and nav bar surfaces.
- Use `BadgeColors.*` constants for all event-type and exam-type chips.
- Use `surface` as `Scaffold` background color.
- Use `secondary` as card/container background and `onSecondary` for content inside it.
- Use `onSecondaryFixed` for subtle tinted accents or dividers inside a card.
- Derive new tokens in `theme.dart` when a component has needs not covered by the existing roles.
- Apply `AppSystemOverlayStyles.base` (or a `.copyWith` of it) at the route level.

### ❌ Don't

- Hard-code hex values inside widget files.
- Use `Colors.white`, `Colors.black`, or any raw `Color(0x...)` for semantic UI colors.
- Reuse `tertiary` / `onTertiary` outside the navigation bar.
- Apply extra `.withOpacity()` or `.withValues(alpha:)` on top of `shadow` or `onSecondaryFixed` — their alpha is already baked in.
- Use `primary` or `onPrimary` as button colors, container fills, or text colors.
- Leave default text theme colors in place when rendering text on gradient or nav bar surfaces — always switch to `onSurfaceVariant`.
- Create a new `SystemUiOverlayStyle` from scratch; always derive from `AppSystemOverlayStyles.base`.
