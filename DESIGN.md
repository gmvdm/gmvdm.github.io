# ZoneSlider Website Design System

This document defines the visual language, design tokens, typography, component patterns, and accessibility standards for the ZoneSlider marketing website (`gmvdm.github.io`). It is derived directly from the ZoneSlider mobile app's Material 3 theme (`shared/.../ui/theme/Color.kt`, `Theme.kt`, `Type.kt`, `TimeZoneListItem.kt`, `TimeZoneSlider.kt`, and `DayNightIndicator.kt`) so the website feels like a natural extension of the app.

---

## 1. Brand & Design Principles

1. **Horological Clarity over Decorative Noise**: ZoneSlider is a precision time-zone utility. Surfaces are calm, tonal, and crisp—never heavy neon glows, arbitrary purple gradients, or low-contrast glassmorphism.
2. **Adaptive Light & Dark by Default**: Just like the app (`ThemeMode.SYSTEM`), the website honors the user's OS color scheme (`color-scheme: light dark`), defaulting to the airy daylight canvas (`#F9F9FF`) in light mode and the astronomical night canvas (`#111318`) in dark mode.
3. **Solar-Phase Chromatic Accents**: The app's signature visual cue is subtle solar tinting (Dawn amber, Dusk coral, Day sky, Night indigo) paired with the Material 3 slate-blue primary (`#415E91`) and warm terracotta tertiary (`#904A43`). The website uses these exact accents purposefully—for status indicators, the graduated time-ruler motif, and subtle card accents.
4. **Typographic Precision**: Editorial-grade hierarchy with fluid, zoom-safe type scales, comfortable reading measures (`60ch–65ch`), balanced headlines, and tabular monospace figures for clock/step/offset metadata.
5. **Accessible by Construction**: Every foreground/background pair meets WCAG 2.1 AA (≥ 4.5:1 normal text, ≥ 3:1 large text and UI boundaries), honors `prefers-contrast: more` (using the app's high-contrast Material 3 palette), `forced-colors: active`, `prefers-reduced-motion: reduce`, and 48px minimum touch targets.

---

## 2. Color System

All colors are sourced from ZoneSlider's Material 3 `Color.kt` and solar component tokens. Tokens are organized in three tiers: **Primitive** (raw app hex values), **Semantic** (light/dark adaptive via `prefers-color-scheme` + `light-dark()`), and **Component**.

### 2.1 Core Semantic Palette

| Semantic Token | Light Mode | Dark Mode | Role & App Equivalent |
|---|---|---|---|
| `--surface` | `#F9F9FF` | `#111318` | Page canvas (`background` / `surface`) |
| `--surface-container-lowest` | `#FFFFFF` | `#0C0E13` | Recessed or pure elevated inset (`surfaceContainerLowest`) |
| `--surface-container-low` | `#F3F3FA` | `#191C20` | Primary cards, funnel container, footer (`surfaceContainerLow`) |
| `--surface-container` | `#EDEDF4` | `#1E2025` | Nested step panels, subtle pills (`surfaceContainer`) |
| `--surface-container-high` | `#E7E8EE` | `#282A2F` | Interactive hover surfaces, icon wells (`surfaceContainerHigh`) |
| `--surface-variant` | `#E0E2EC` | `#44474E` | Unselected card base / dividers (`surfaceVariant`) |
| `--on-surface` | `#191C20` | `#E2E2E9` | Primary headings & body text (`onSurface`) |
| `--on-surface-variant` | `#44474E` | `#C4C6D0` | Secondary descriptions & labels (`onSurfaceVariant`) |
| `--outline` | `#74777F` | `#8E9099` | Strong UI control borders (`outline`) |
| `--outline-variant` | `#C4C6D0` | `#44474E` | Hairline card borders & ruler ticks (`outlineVariant`) |
| `--primary` | `#415E91` | `#AAC7FF` | Primary CTA fill, brand accent, links (`primary`) |
| `--on-primary` | `#FFFFFF` | `#0B305F` | Text/icons on `--primary` (`onPrimary`) |
| `--primary-container` | `#D7E3FF` | `#284777` | Highlighted badges, active pills (`primaryContainer`) |
| `--on-primary-container` | `#284777` | `#D7E3FF` | Text/icons on `--primary-container` (`onPrimaryContainer`) |
| `--secondary` | `#565E71` | `#BEC6DC` | Secondary accents, snapped ruler ticks (`secondary`) |
| `--secondary-container` | `#DAE2F9` | `#3E4759` | Subtle secondary containers (`secondaryContainer`) |
| `--on-secondary-container` | `#3E4759` | `#DAE2F9` | Text on secondary containers (`onSecondaryContainer`) |
| `--tertiary` | `#904A43` | `#FFB4AB` | "Now" ruler indicator, warm highlight (`tertiary`) |
| `--tertiary-container` | `#FFDAD6` | `#73342D` | Warm notice/status pills (`tertiaryContainer`) |
| `--on-tertiary-container` | `#73342D` | `#FFDAD6` | Text on tertiary containers (`onTertiaryContainer`) |

### 2.2 Solar Phase Accents (Signature Motif)

Sourced from `TimeZoneListItem.kt` and `DayNightIndicator.kt`:

| Token | Light Mode | Dark Mode | Usage |
|---|---|---|---|
| `--solar-dawn` | `#D97706` | `#FFB74D` | Twilight/dawn icon & subtle warm accent |
| `--solar-dusk` | `#E66A43` | `#FF8A65` | Dusk horizon accent |
| `--solar-day` | `#FFF3C4` | `#90CAF9` | Subtle daytime surface wash (mixed at ≤ 14%) |
| `--solar-night` | `#3949AB` | `#1A237E` | Subtle nighttime surface wash (mixed at ≤ 16%) |

### 2.3 High-Contrast & Forced-Colors Overrides

- **`@media (prefers-contrast: more)`**: Maps directly to ZoneSlider's `*HighContrast` tokens in `Color.kt` (e.g., Light `--primary: #042B5B`, `--on-surface: #000000`, `--outline: #292C33`; Dark `--primary: #EBF0FF`, `--on-primary: #000000`, `--on-surface: #FFFFFF`, `--outline: #EEEFF9`).
- **`@media (forced-colors: active)`**: Uses CSS system color keywords (`Canvas`, `CanvasText`, `LinkText`, `ButtonText`, `Highlight`) and explicit `1px solid` borders on cards, pills, and buttons so no boundary relies on shadows or background fills.

### 2.4 Contrast Verification Targets (WCAG 2.1 AA)

| Pair | Light Ratio | Dark Ratio | Requirement |
|---|---|---|---|
| `--on-surface` on `--surface` | 16.30:1 | 14.41:1 | ≥ 4.5:1 (Pass AAA) |
| `--on-surface-variant` on `--surface` | 8.87:1 | 10.91:1 | ≥ 4.5:1 (Pass AAA) |
| `--on-surface-variant` on `--surface-container-low` | 8.42:1 | 10.04:1 | ≥ 4.5:1 (Pass AAA) |
| `--on-primary` on `--primary` | 6.49:1 | 7.69:1 | ≥ 4.5:1 (Pass AA/AAA) |
| `--on-primary-container` on `--primary-container` | 7.23:1 | 7.23:1 | ≥ 4.5:1 (Pass AAA) |
| `--on-tertiary-container` on `--tertiary-container` | 7.20:1 | 7.20:1 | ≥ 4.5:1 (Pass AAA) |
| `--primary` (text/link) on `--surface` | 6.19:1 | 10.90:1 | ≥ 4.5:1 (Pass AA/AAA) |
| `--outline` (control border) on `--surface` | 4.27:1 | 5.84:1 | ≥ 3.0:1 (Pass AA) |

---

## 3. Typography System

### 3.1 Font Families

Loaded via `<link rel="preconnect">` + `<link rel="stylesheet">` in HTML `<head>` (never render-blocking CSS `@import`):

| Role | Token | Stack | Rationale |
|---|---|---|---|
| **Display & Headings** | `--font-display` | `'Plus Jakarta Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` | Clean geometric-humanist character that harmonizes with Material 3 / Android Roboto and iOS SF Pro with strong optical poise at large sizes. |
| **Body & UI** | `--font-body` | `'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` | High x-height, unambiguous numerals, exceptional readability at `1rem` in both light and dark modes. |
| **Monospace / Clock & Meta** | `--font-mono` | `'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace` | Honors the app's `FontFamily.Monospace` for clock readouts, GMT offsets, step counters, and ruler graduations. |

### 3.2 Fluid Type Scale

All font sizes use `rem` (never `px`). Fluid `clamp()` ranges combine `rem + vw` and keep `max ≤ 2.5 × min` so browser zoom up to 200% works cleanly (WCAG 1.4.4). Line heights are always unitless.

| Style | Token | Size | Line Height | Weight | Tracking | Wrapping / Notes |
|---|---|---|---|---|---|---|
| **Display Hero (`h1`)** | `--text-display` | `clamp(2.25rem, 1.5rem + 3vw, 3.5rem)` | `1.08` | `700` | `-0.03em` | `text-wrap: balance` |
| **Section Title (`h2`)** | `--text-h2` | `clamp(1.625rem, 1.25rem + 1.5vw, 2.25rem)` | `1.18` | `700` | `-0.025em` | `text-wrap: balance` |
| **Card / Subhead (`h3`)** | `--text-h3` | `1.1875rem` | `1.3` | `600` | `-0.015em` | `text-wrap: balance` |
| **Lead Paragraph** | `--text-lead` | `clamp(1.0625rem, 1rem + 0.35vw, 1.25rem)` | `1.55` | `400` | `-0.005em` | `text-wrap: pretty`, `max-inline-size: 54ch` |
| **Body Default** | `--text-body` | `1rem` | `1.6` | `400` | `0` | `text-wrap: pretty`, `max-inline-size: 65ch` |
| **Small / UI Meta** | `--text-sm` | `0.875rem` | `1.5` | `400–500` | `0` | Helper text, footers, nav |
| **Mono Label / Eyebrow** | `--text-mono-label` | `0.75rem` | `1.4` | `500` | `0.06em` | `--font-mono`, `font-variant-numeric: tabular-nums` |

### 3.3 Typographic Rules

- **No fixed heights on text containers**: Buttons, pills, badges, and cards use `min-block-size` and padding—never fixed `height`—to comply with WCAG 1.4.12 (Text Spacing).
- **Tabular numerals**: Apply `font-variant-numeric: tabular-nums` on step badges, ruler hour labels, and any time/date strings.
- **Readable measure**: Cap long-form prose (`.privacy-content` paragraphs/lists) to `65ch` and hero lead text to `54ch`.
- **Overflow protection**: Apply `overflow-wrap: break-word` on prose and links; avoid `white-space: nowrap` on running text or buttons that must reflow at `320px`.
- **Restrained emphasis**: Avoid excessive all-caps; reserve uppercase styling only for tiny monospace eyebrows (`--text-mono-label`) with positive letter spacing.

---

## 4. Spacing, Layout & Shape

### 4.1 Spacing Scale (4px / 8px Base Grid)

Matches the app's `8dp` base unit and `48dp` touch-target standard:

| Token | Value | Pixel Equiv (16px root) | Typical Use |
|---|---|---|---|
| `--space-1` | `0.25rem` | `4px` | Micro gaps, icon-text tight spacing |
| `--space-2` | `0.5rem` | `8px` | Base grid unit, inline badge gaps |
| `--space-3` | `0.75rem` | `12px` | Compact control padding, step meta gaps |
| `--space-4` | `1rem` | `16px` | Standard card internal gaps, mobile container padding |
| `--space-5` | `1.25rem` | `20px` | Header vertical padding, panel insets |
| `--space-6` | `1.5rem` | `24px` | Card padding, grid gaps |
| `--space-8` | `2rem` | `32px` | Desktop container padding, section element spacing |
| `--space-10` | `2.5rem` | `40px` | Long-form article horizontal padding |
| `--space-12` | `3rem` | `48px` | Minimum interactive touch target (`--touch-target`) |
| `--space-16` | `4rem` | `64px` | Section vertical padding (mobile) |
| `--space-24` | `6rem` | `96px` | Section vertical padding (desktop) |

### 4.2 Shape & Radius Scale

Mirrors `DESIGN.md` (`8dp / 16dp / 24dp`) and `TimeZoneListItem.kt` (`12dp` time pill, `16dp` card):

| Token | Value | Use |
|---|---|---|
| `--radius-sm` | `8px` | Small buttons, inline badges, nav links |
| `--radius-control` | `12px` | Primary CTA buttons, time pills, inner step wells |
| `--radius-md` | `16px` | Feature cards, inner funnel step container |
| `--radius-lg` | `24px` | Primary funnel card, privacy article surface |
| `--radius-pill` | `9999px` | Status chips, step number circles, secondary iOS pill |

Progressive enhancement: apply `corner-shape: squircle` on app icon marks and large cards where supported.

### 4.3 Layout Grid & Breakpoints

- **Max page width**: `--container-max: 1120px` (gives generous breathing room without ultra-wide line sprawl).
- **Breakpoints**:
  - Mobile-first base (`320px+`)
  - `640px` (`sm`): Side-by-side funnel steps, horizontal footer/fallback strips
  - `868px` (`md`): Multi-column feature grid (`repeat(3, minmax(0, 1fr))`), expanded hero spacing

---

## 5. Components

### 5.1 Header (`.header`)
- Sticky top bar (`position: sticky; top: 0`) with `--surface` translucent backdrop (`color-mix(in oklab, var(--surface) 88%, transparent)`) and `1px solid var(--outline-variant)` bottom hairline.
- Contains brand lockup (app icon + `ZoneSlider` wordmark using `--on-surface` + `--primary` accent on `Slider`) and primary navigation links with `min-block-size: 44px` hit areas.
- Includes a visually hidden **Skip to main content** link (`.skip-link`) visible on `:focus-visible`.

### 5.2 Horological Ruler Motif (`.time-ruler`)
- A subtle decorative graduated tick-mark bar inspired directly by `TimeZoneSlider.kt` (major hour ticks in `--outline-variant`, highlighted hour labels in `--font-mono`, and a crisp `--tertiary` "now" indicator needle).
- Marked `aria-hidden="true"` so it adds unmistakable product character without cluttering assistive technology.

### 5.3 Android 2-Step Onboarding Funnel Card (`.android-funnel-card`)
- Surface: `--surface-container-low` with `1px solid var(--outline-variant)` border and `--radius-lg`.
- Header: Android icon in `--primary`, title (`h2`), concise instruction text.
- Nested step well (`.funnel-steps`): `--surface-container` with `--radius-md` containing:
  - **Step 1**: Numbered circular badge (`--primary-container` / `--on-primary-container`, `tabular-nums`), title, subtext, and solid primary CTA button (`--primary` fill, `--on-primary` text, `min-block-size: 3rem`, wraps gracefully if text enlarges).
  - **Connector**: Directional arrow (`--outline`) that rotates `90deg` when stacked on mobile.
  - **Step 2**: Numbered circular badge, title, subtext, and official Google Play badge button (`min-block-size: 3rem`).
- Footer: Email auto-join fallback link (`--primary` text with persistent underline).

### 5.4 Secondary iOS Strip (`.ios-secondary-strip`)
- Positioned below the Android funnel card at lower visual weight (`--surface-container-low` pill with `1px solid var(--outline)` border meeting ≥ 3:1 non-text contrast).
- Clearly offers Apple TestFlight access without competing with the primary Android funnel.

### 5.5 Feature Cards (`.feature-card`)
- Surface: `--surface-container-low` with `1px solid var(--outline-variant)` and `--radius-md`.
- Subtle Material 3 solar-phase top accent bar or tinted icon well (`--primary-container` / `--tertiary-container` / `--secondary-container`) reflecting the app's day/twilight/night visual system.
- Hover transitions shift border to `--outline` and gently lift (`translateY(-2px)`), disabled under `prefers-reduced-motion: reduce`.

### 5.6 Long-Form Content / Privacy Policy (`.privacy-content`)
- Uses the same `--surface-container-low` card surface, capped prose width (`max-inline-size: 65ch` on paragraphs/lists), clear heading hierarchy (`h1` -> `h2` -> `h3`), and high-contrast underlined links.

---

## 6. Architecture & Accessibility Standards

- **CSS Cascade Layers**: `@layer reset, base, theme, components, utilities;`. No global `*` reset selectors.
- **Logical Properties**: Use `margin-block`, `padding-inline`, `border-block-end`, `max-inline-size`, `min-block-size` wherever layout should adapt to writing modes.
- **Browser UI Theming**:
  - `<meta name="color-scheme" content="light dark">` in `<head>`.
  - `color-scheme: light dark`, `accent-color`, `scrollbar-color` (never transitioned), and `::selection` on `:root`.
- **Focus Indicators**: Visible `2px solid var(--primary)` with `3px` offset on `:focus-visible`.
- **Motion**: Wrap decorative animations and hover lifts in `@media (prefers-reduced-motion: no-preference)` or zero them in `@media (prefers-reduced-motion: reduce)`.
