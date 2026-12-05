---
version: alpha
name: ZoneSlider
description: Horological Material 3 design system for the ZoneSlider timezone visualizer and converter website, featuring adaptive light and dark themes, solar-phase chromatic accents, and strict typographic discipline.
colors:
  primary: "#415E91"
  on-primary: "#FFFFFF"
  secondary: "#565E71"
  tertiary: "#904A43"
  light:
    surface: "#F9F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F3FA"
    surface-container: "#EDEDF4"
    surface-container-high: "#E7E8EE"
    surface-container-highest: "#E2E2E9"
    surface-variant: "#E0E2EC"
    on-surface: "#191C20"
    on-surface-variant: "#44474E"
    outline: "#74777F"
    outline-variant: "#C4C6D0"
    primary: "#415E91"
    on-primary: "#FFFFFF"
    primary-container: "#D7E3FF"
    on-primary-container: "#284777"
    secondary: "#565E71"
    on-secondary: "#FFFFFF"
    secondary-container: "#DAE2F9"
    on-secondary-container: "#3E4759"
    tertiary: "#904A43"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDAD6"
    on-tertiary-container: "#73342D"
    solar-dawn: "#D97706"
    solar-dusk: "#E66A43"
    solar-day: "#FFF3C4"
    solar-night: "#3949AB"
  dark:
    surface: "#111318"
    surface-container-lowest: "#0C0E13"
    surface-container-low: "#191C20"
    surface-container: "#1E2025"
    surface-container-high: "#282A2F"
    surface-container-highest: "#33353A"
    surface-variant: "#44474E"
    on-surface: "#E2E2E9"
    on-surface-variant: "#C4C6D0"
    outline: "#8E9099"
    outline-variant: "#44474E"
    primary: "#AAC7FF"
    on-primary: "#0B305F"
    primary-container: "#284777"
    on-primary-container: "#D7E3FF"
    secondary: "#BEC6DC"
    on-secondary: "#283141"
    secondary-container: "#3E4759"
    on-secondary-container: "#DAE2F9"
    tertiary: "#FFB4AB"
    on-tertiary: "#561E19"
    tertiary-container: "#73342D"
    on-tertiary-container: "#FFDAD6"
    solar-dawn: "#FFB74D"
    solar-dusk: "#FF8A65"
    solar-day: "#90CAF9"
    solar-night: "#1A237E"
typography:
  brand-wordmark:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: -0.015em
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Inter
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.25
  label-tabular:
    fontFamily: Inter
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 1.4
    fontFeature: '"tnum"'
  sm:
    headline-display:
      fontFamily: Plus Jakarta Sans
      fontSize: 2.5rem
      fontWeight: 800
      lineHeight: 1.05
      letterSpacing: -0.035em
    headline-lg:
      fontFamily: Plus Jakarta Sans
      fontSize: 1.5rem
      fontWeight: 700
      lineHeight: 1.18
      letterSpacing: -0.025em
  lg:
    headline-display:
      fontFamily: Plus Jakarta Sans
      fontSize: 4rem
      fontWeight: 800
      lineHeight: 1.05
      letterSpacing: -0.035em
    headline-lg:
      fontFamily: Plus Jakarta Sans
      fontSize: 2.125rem
      fontWeight: 700
      lineHeight: 1.18
      letterSpacing: -0.025em
rounded:
  sm: 8px
  control: 12px
  md: 16px
  lg: 24px
  full: 9999px
spacing:
  unit: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 96px
  touch-target: 48px
  container-max: 1120px
  mobile:
    margin: 16px
    gutter: 20px
    section-gap: 64px
  desktop:
    margin: 32px
    gutter: 24px
    section-gap: 96px
motion:
  state-change:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
components:
  button-primary:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.control}"
    height: 48px
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.light.on-primary-container}"
  card-funnel:
    backgroundColor: "{colors.light.surface-container-low}"
    textColor: "{colors.light.on-surface}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-feature:
    backgroundColor: "{colors.light.surface-container-low}"
    textColor: "{colors.light.on-surface}"
    rounded: "{rounded.md}"
    padding: 24px
  strip-secondary:
    backgroundColor: "{colors.light.surface-container-low}"
    textColor: "{colors.light.on-surface-variant}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    height: 48px
    padding: 8px
  prose-article:
    backgroundColor: "{colors.light.surface-container-low}"
    textColor: "{colors.light.on-surface-variant}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
---

# ZoneSlider Design System

This document is the single source of truth for the ZoneSlider marketing website (`gmvdm.github.io`). Derived directly from the ZoneSlider mobile app's Material 3 theme (`Color.kt`, `Theme.kt`, `Type.kt`, `TimeZoneListItem.kt`, `TimeZoneSlider.kt`, and `DayNightIndicator.kt`), it pairs machine-readable design tokens above with editorial guidance below.

## Overview

ZoneSlider is a precision horological utility for global teams. Its aesthetic balances **calm Material 3 tonal clarity** with **astronomical precision**: surfaces are crisp, breathable, and grounded in cool slate-blue neutrals, accented only by deliberate solar-phase cues (dawn amber, dusk coral, day sky, and night indigo).

The interface favors immediate legibility and uncluttered hierarchy over decorative chrome. It adapts natively to the user's OS color scheme (`light` by default on an airy daylight canvas; `dark` on a deep astronomical night canvas), letting bold architectural display typography, a graduated 24-hour time ruler, and a clear two-step onboarding funnel carry the experience without filler badges, eyebrow kickers, or nested card cages.

## Colors

The color system is rooted in ZoneSlider's Material 3 tonal palette and solar-phase component tokens. Every surface and foreground pairing is calibrated for WCAG 2.1 AA/AAA contrast in both light and dark modes.

### Brand & Interactive Accents
- **Slate Meridian Blue (`#415E91` light / `#AAC7FF` dark):** Primary brand accent, primary CTA fill, focus rings, and links. Conveys calm precision and reliability.
- **On-Primary Ink (`#FFFFFF` light / `#0B305F` dark):** High-contrast text and iconography on primary interactive fills.
- **Horizon Terracotta (`#904A43` light / `#FFB4AB` dark):** Tertiary accent reserved for the "now" meridian needle on the 24-hour ruler and warm focal accents.
- **Muted Slate Secondary (`#565E71` light / `#BEC6DC` dark):** Supporting accents and subtle secondary containers.

### Surface & Neutral Hierarchy
- **Daylight Canvas / Astronomical Night (`#F9F9FF` light / `#111318` dark):** Primary page background (`surface`), slightly cool-tinted to avoid sterile white or harsh black.
- **Tonal Card Surface (`#F3F3FA` light / `#191C20` dark):** Elevated cards, onboarding funnel container, privacy article, and footer (`surface-container-low`).
- **Recessed Panel (`#EDEDF4` light / `#1E2025` dark):** Subtle tonal grouping inside cards (`surface-container`) without needing heavy inner borders.
- **Interactive Hover Well (`#E7E8EE` light / `#282A2F` dark):** Hover surfaces for navigation links and interactive pills (`surface-container-high`).
- **Deep Graphite / Starlight Ink (`#191C20` light / `#E2E2E9` dark):** Primary headings and high-emphasis body copy (`on-surface`).
- **Muted Slate Ink (`#44474E` light / `#C4C6D0` dark):** Secondary descriptions, helper text, and navigation labels (`on-surface-variant`).
- **Control Outline & Hairline (`#74777F` / `#C4C6D0` light; `#8E9099` / `#44474E` dark):** Strong interactive boundaries (`outline`, ≥ 3:1 contrast) and subtle structural dividers (`outline-variant`).

### Solar-Phase Chromatic Accents
Sourced from `TimeZoneListItem.kt` and `DayNightIndicator.kt` to evoke the 24-hour solar cycle at subtle wash intensities (mixed at ≤ 14% into surface containers):
- **Dawn Amber (`#D97706` light / `#FFB74D` dark):** Morning horizon warmth.
- **Dusk Coral (`#E66A43` light / `#FF8A65` dark):** Evening twilight glow.
- **Daylight Sky (`#FFF3C4` light / `#90CAF9` dark):** Subtle midday wash.
- **Midnight Indigo (`#3949AB` light / `#1A237E` dark):** Deep night wash.

### High-Contrast & Forced-Colors Adaptation
- **`prefers-contrast: more`**: Switches automatically to ZoneSlider's high-contrast Material 3 palette (Light: `--primary: #042B5B`, `--on-surface: #000000`, `--outline: #292C33`; Dark: `--primary: #EBF0FF`, `--on-primary: #000000`, `--on-surface: #FFFFFF`, `--outline: #EEEFF9`).
- **`forced-colors: active`**: Uses CSS system color keywords (`Canvas`, `CanvasText`, `ButtonFace`, `ButtonText`, `Highlight`) with explicit `1px solid` borders on every surface and control.

## Typography

ZoneSlider uses a purposeful **2-font pairing** loaded cleanly via `<link rel="preconnect">` and `<link rel="stylesheet">` (never render-blocking `@import`). No third monospace font is loaded; numeric alignment for clock readouts, ruler graduations, and step badges is achieved with `font-variant-numeric: tabular-nums` on **Inter**.

- **Plus Jakarta Sans (Display & UI Emphasis):** Geometric-humanist display face used for `h1`–`h3`, navbar brand wordmark, and primary action labels. Tight negative tracking (`-0.035em` on hero `h1`, `-0.025em` on `h2`) gives headlines architectural poise.
- **Inter (Body & Tabular Data):** High x-height sans-serif used for body prose, helper text, navigation, and tabular clock/step figures.

### Strict 3-Size Body Discipline
Below the hero, the page locks to **3 consistent font sizes** (the hero `<h1>` and navbar brand wordmark are exempt):
1. **Section Heading (`h2`):** Fluid `clamp(1.5rem, 1.25rem + 1.2vw, 2.125rem)`, weight `700`, line-height `1.18`.
2. **Body Default (`body`, `p`, `li`, `h3`, primary CTA):** `1rem` (`16px`), line-height `1.6` for prose (`1.35` for `h3`, `1.25` for buttons). Card subheadings (`h3`) and step titles differentiate via `Plus Jakarta Sans`, weight `600`–`700`, and `--on-surface` color rather than extra intermediate font sizes.
3. **Small UI & Tabular Meta (`nav`, helper text, footer, ruler labels):** `0.875rem` (`14px`), line-height `1.4`–`1.5`. **No text smaller than `14px` (`0.875rem`) appears above the fold.**

### Typographic Rules
- **Fluid & Zoom-Safe**: Fluid `clamp()` ranges combine `rem + vw` and keep `max ≤ 2.5 × min` so 200% browser zoom works cleanly (WCAG 1.4.4).
- **Readable Measure**: Cap long-form prose (`p`, `ul` in `.privacy-content`) to `65ch` and hero supporting copy to `52ch` (`≤ 25` words).
- **Consistent Body Scale**: All body paragraphs and lists render at `1rem`; never split consecutive paragraphs into an oversized lead style above smaller body copy.
- **Wrapping & Spacing**: Apply `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs, `overflow-wrap: break-word` on prose/links, and never set fixed `height` on text containers (use `min-block-size` and padding for WCAG 1.4.12).

## Layout & Spacing

The layout uses a **mobile-first fluid grid** capped at a `1120px` (`70rem`) maximum container width, governed by an **8px base spacing unit** (with a `4px` half-step for micro-alignments) and a **`48px` (`3rem`) minimum touch target** for all primary interactive controls.

- **Edge Margins**: `16px` (`1rem`) on mobile (`< 640px`), expanding to `32px` (`2rem`) on tablet and desktop (`≥ 640px`).
- **Breakpoints**:
  - Base (`320px+`): Single-column stacked hero, stacked funnel steps with rotated connector arrow, single-column feature list.
  - `640px` (`sm`): Side-by-side funnel steps inside the onboarding card, horizontal footer bar, expanded container padding.
  - `868px` (`md`): Three-column feature grid (`repeat(3, minmax(0, 1fr))`), generous vertical section cadence (`64px`–`96px`).
- **Full-Bleed Opening**: The hero's subtle solar-horizon tint bleeds seamlessly to the top edge (`y = 0`) behind a borderless sticky header, keeping the brand mark, headline, time ruler, and primary Android onboarding funnel clearly framed above the fold.

## Elevation & Depth

Depth is communicated primarily through **Material 3 tonal surface stepping** and hairline outlines rather than heavy drop shadows:

- **Level 0 (Canvas):** `--surface` (`#F9F9FF` / `#111318`) with a faint radial solar wash at the top of the hero.
- **Level 1 (Primary Cards & Prose):** `--surface-container-low` (`#F3F3FA` / `#191C20`) paired with a `1px solid var(--outline-variant)` border and soft ambient shadow (`0 4px 12px rgba(25, 28, 32, 0.07)` light / `0 6px 20px rgba(0, 0, 0, 0.36)` dark).
- **Level 2 (Tonal Grouping):** `--surface-container` (`#EDEDF4` / `#1E2025`) used inside the onboarding card to group the two sequential steps **without** a nested outer border—avoiding card-in-card visual clutter.
- **Sticky Header on Scroll:** Transparent and borderless at `y = 0`; smoothly gains a frosted translucent backdrop (`color-mix(in oklab, var(--surface) 88%, transparent)` + `backdrop-filter: blur(12px)`) and `1px` bottom hairline once scrolled.

## Shapes

The shape language mirrors the ZoneSlider mobile app's rounded geometry (`8dp` / `12dp` / `16dp` / `24dp`):

- **Small Interactive & Nav (`8px`):** Navigation links, skip link, footer links.
- **Controls & Icon Wells (`12px`):** Primary CTA button, Google Play badge link, feature icon containers.
- **Feature Cards & Inner Step Regions (`16px`):** Standard content cards and tonal step panels.
- **Primary Containers (`24px`):** Android onboarding funnel card and Privacy Policy article surface.
- **Full Pill (`9999px`):** Step number badges and the secondary iOS TestFlight strip.
- **Progressive Enhancement:** Apply `corner-shape: squircle` on app icon marks and `24px` primary cards where supported.

## Motion & Micro-interaction

Motion is crisp, restrained, and strictly purposeful. Nothing loops idly, and nothing animates layout-triggering properties—only `transform`, `opacity`, `color`, `background-color`, `border-color`, and `box-shadow`.

- **Interactive State Changes (`160ms`, `cubic-bezier(0.22, 1, 0.36, 1)`):** Hover color shifts, button press feedback, and subtle `translateY(-1px)` lifts on interactive controls.
- **Surface Entrances (`240ms`, `cubic-bezier(0.22, 1, 0.36, 1)`):** Feature card hover lifts (`translateY(-2px)`) and progressive scroll-linked reveals (`animation-timeline: view()`).
- **Scroll-Driven Header Separation:** Uses CSS `animation-timeline: scroll()` (inside `@supports`) to transition the borderless header into a frosted bar over the first `32px` of scroll.
- **Cross-Document View Transitions:** Uses `@view-transition { navigation: auto; }` for smooth native navigation between the home page and Privacy Policy.
- **Reduced Motion:** Under `@media (prefers-reduced-motion: reduce)`, all transitions, scroll-driven animations, view transitions, hover transforms, and smooth scrolling are disabled immediately.

## Voice & Content Strategy

- **Tone of Voice:** Clear, calm, and direct. Lead with concrete user benefits ("See every timezone move together") rather than marketing buzzwords ("seamless", "reimagined", "elevate") or raw specs.
- **Capitalization:** Sentence case across all headings, navigation links, buttons, and labels (preserving proper nouns like *ZoneSlider*, *Android*, *Google Group*, *Google Play*, *Apple*, *TestFlight*, and *Material 3*).
- **Punctuation:** Avoid em-dashes (`—`) and spaced en-dashes in UI copy and page titles; use concise phrasing, colons, or pipes (`|`).
- **Terminology:** Always write "ZoneSlider" (one word, camel-cased), "timezones" (consistent throughout UI), "beta" (not "early access" in one place and "closed beta" in another), and "TestFlight" for iOS.
- **Action Labels:** Use specific verb phrases that name the outcome ("Join Google Group", "Download on Google Play", "Download iOS beta on TestFlight").
- **Numbers & Time:** Use 24-hour `HH:MM` notation (`00:00`–`24:00`) with `tabular-nums` on the horological ruler.

## Components

### Header (`.header`)
Single-line sticky top bar (`position: sticky; inset-block-start: 0`). The brand lockup (squircle app icon + `ZoneSlider` wordmark at `1.25rem` bold) carries stronger visual presence than the right-aligned navigation link (`0.875rem`). Starts borderless over the hero canvas at `y = 0` and reveals a frosted backdrop + hairline border on scroll. Preceded by a focus-visible `.skip-link`.

### Horological 24-Hour Time Ruler (`.time-ruler`)
Signature product motif inspired by `TimeZoneSlider.kt`. Features 24-hour graduated ticks (`00:00` to `24:00` in `0.875rem` `tabular-nums`), a subtle solar-cycle horizon gradient (night → dawn → day → dusk → night), and a crisp `--tertiary` meridian needle at `12:00`. Marked `aria-hidden="true"` so it adds instant product recognition without cluttering screen readers.

### Android 2-Step Onboarding Funnel Card (`.android-funnel-card`)
Primary conversion container on `--surface-container-low` (`--radius-lg`, `1px solid var(--outline-variant)`). Houses the Android icon, concise `h2` title, one-sentence instruction, and a borderless `--surface-container` step region (`.funnel-steps`) containing:
- **Step 1:** Circular tabular badge (`1`), step title/subtext, and the page's single primary CTA button (`--primary` fill, `--on-primary` text, `min-block-size: 48px`).
- **Connector:** Directional arrow (`--outline`) rotating `90deg` on mobile.
- **Step 2:** Circular tabular badge (`2`), step title/subtext, and the official Google Play badge link (`min-block-size: 48px`).
- **Fallback Footer:** Underlined `mailto:` auto-join link for users who prefer email signup.

### Secondary iOS Strip (`.ios-secondary-strip`)
Compact pill container (`--surface-container-low`, `1px solid var(--outline)` meeting ≥ 3:1 non-text contrast, `min-block-size: 48px`) placed beneath the Android funnel at lower visual weight for Apple TestFlight testers.

### Feature Cards (`.feature-card`)
Three-column responsive grid (`≥ 868px`) on `--surface-container-low` (`--radius-md`, `1px solid var(--outline-variant)`), each carrying a subtle 12% solar-phase surface wash (`--feature-card--solar`, `--feature-card--primary`, `--feature-card--secondary`) and a `44px` tinted icon well. Starts directly with `<h2>` above the grid (no eyebrow kicker).

### Privacy Policy Article (`.privacy-content`)
Long-form reading surface (`--surface-container-low`, `--radius-lg`) with `65ch` prose measure, consistent `1rem` paragraph and list sizing, clear heading hierarchy (`h1` → `h2` → `h3`), and persistent underlined links.

## Do's and Don'ts

- **Do** start every section directly with its `<h1>` or `<h2>` heading—let typographic scale and whitespace establish hierarchy.
- **Don't** add pre-heading ALL-CAPS eyebrow kickers, decorative non-interactive status pills/badges, or fake pulsing "LIVE" dots.
- **Do** stay within 2 font families (`Plus Jakarta Sans` + `Inter`) and 3 body font sizes below the hero, using `tabular-nums` for clocks and counters.
- **Don't** load a third monospace webfont or place any text smaller than `14px` (`0.875rem`) above the fold.
- **Do** group related controls inside cards using surface tint (`--surface-container`) or whitespace.
- **Don't** nest bordered cards inside bordered cards or use `transition: all`.
- **Do** keep desktop navigation on a single compact line with a borderless header at `y = 0` that separates cleanly on scroll.
- **Don't** split body paragraphs into mismatched `.lead` vs. body font sizes or use em-dashes in UI copy.
- **Do** preserve WCAG 2.1 AA/AAA contrast, `48px` primary touch targets, `prefers-reduced-motion`, `prefers-contrast: more`, and `forced-colors: active`.

## Accessibility & Modern Web Standards

### Verified Contrast Targets (WCAG 2.1 AA / AAA)

| Pair | Light Ratio | Dark Ratio | Requirement |
|---|---|---|---|
| `--on-surface` on `--surface` | 16.30:1 | 14.41:1 | ≥ 4.5:1 (AAA) |
| `--on-surface-variant` on `--surface` | 8.87:1 | 10.91:1 | ≥ 4.5:1 (AAA) |
| `--on-surface-variant` on `--surface-container-low` | 8.42:1 | 10.04:1 | ≥ 4.5:1 (AAA) |
| `--on-primary` on `--primary` | 6.49:1 | 7.69:1 | ≥ 4.5:1 (AA/AAA) |
| `--on-primary-container` on `--primary-container` | 7.23:1 | 7.23:1 | ≥ 4.5:1 (AAA) |
| `--on-tertiary-container` on `--tertiary-container` | 7.20:1 | 7.20:1 | ≥ 4.5:1 (AAA) |
| `--primary` (text/link) on `--surface` | 6.19:1 | 10.90:1 | ≥ 4.5:1 (AA/AAA) |
| `--outline` (control border) on `--surface` | 4.27:1 | 5.84:1 | ≥ 3.0:1 (AA) |

### CSS & Platform Architecture
- **Cascade Layers:** `@layer reset, base, theme, components, utilities;` with explicit element lists (no global `*` reset).
- **Logical Properties:** `margin-block`, `padding-inline`, `border-block-end`, `max-inline-size`, `min-block-size`.
- **Adaptive Theming:** `<meta name="color-scheme" content="light dark">`, `color-scheme: light dark`, `light-dark()` with `@media (prefers-color-scheme: dark)` fallback, `accent-color`, `scrollbar-color` (never transitioned), and `::selection`.
- **Focus Indicators:** `2px solid var(--primary)` with `3px` offset on `:focus-visible`.
- **Progressive Enhancements:** `@view-transition { navigation: auto; }`, CSS scroll-driven animations (`animation-timeline: scroll()` and `view()`), and `corner-shape: squircle`—each guarded with `@supports` and `@media (prefers-reduced-motion: no-preference)`.
