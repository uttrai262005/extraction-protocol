# UI Context

## Theme

Dark tactical HUD over a stylized low-poly 3D world. The in-raid HUD stays
minimal and diegetic-leaning (thin lines, sharp corners, low visual noise)
so it doesn't compete with the 3D scene. Menu screens (Main Menu, Stash,
Raid End) use a slightly heavier dark panel style with more contrast since
there's no gameplay behind them competing for attention. No light mode.

## Colors

Defined as USS custom properties (Unity UI Toolkit) in a shared
`theme.uss` file. All UI documents reference these variables — no hardcoded
hex values in individual screen stylesheets.

| Role                 | USS Variable          | Value     |
| -------------------- | ---------------------- | --------- |
| HUD background/panel | `--bg-panel`           | `#12161A` |
| HUD panel (raised)   | `--bg-panel-raised`    | `#1B2127` |
| Primary text         | `--text-primary`       | `#E8ECEF` |
| Muted/secondary text | `--text-muted`         | `#8A939B` |
| Accent (tactical)    | `--accent-primary`     | `#C9A227` |
| Accent (alert/zone)  | `--state-danger`       | `#C4442E` |
| Success/extraction   | `--state-success`      | `#3F9E5B` |
| Border/divider       | `--border-default`     | `#2A3138` |
| Health bar fill      | `--health-fill`        | `#C4442E` |
| Stamina bar fill     | `--stamina-fill`       | `#3E8FB0` |

Rationale: a desaturated dark base keeps the 3D world readable through the
HUD; amber (`--accent-primary`) reads as "tactical/military" without being a
cliché pure red/orange; danger/success are reserved exclusively for the
hazard zone and extraction states so their meaning stays unambiguous.

## Typography

| Role              | Font                          | Variable        |
| ------------------ | ------------------------------ | ---------------- |
| HUD / UI text      | Roboto Condensed (or similar geometric condensed sans bundled with the project) | `--font-hud`  |
| Headings / menus   | Same family, bold weight       | `--font-heading` |
| Numeric readouts (ammo, timers) | Tabular-figure variant of the same family, or a monospace fallback | `--font-mono` |

Condensed fonts are used deliberately for HUD elements (ammo counter, zone
timer, health) to fit tightly in corners without consuming screen space.

## Spacing & Radius

| Context                       | Value          |
| ------------------------------ | -------------- |
| HUD element corner radius      | `0px` (sharp, tactical) |
| Menu panel corner radius       | `4px`          |
| Button corner radius           | `2px`          |
| Base spacing unit              | `8px` (all padding/margins are multiples of this) |

## UI Framework

Unity UI Toolkit (UI Documents). Each screen is a `.uxml` layout + `.uss`
stylesheet pair, bound by one C# controller class in
`Scripts/UI/<ScreenName>/`. Shared visual tokens live in
`Assets/_Project/UI/theme.uss`, imported by every screen-specific stylesheet.

## Layout Patterns

- **In-raid HUD**: corners-and-edges layout — health/stamina bottom-left,
  ammo/weapon info bottom-right, zone timer top-center, no central
  crosshair clutter beyond a minimal dot/cross reticle. HUD never occupies
  the center of the screen except the reticle itself.
- **Inventory screen**: full-screen overlay pausing raid time, split into a
  grid-based inventory panel (left/center) and an equipped-items panel
  (right), following the grid/slot model defined in
  `project-overview.md`.
- **Main Menu / Stash**: centered vertical panel over a blurred/dimmed
  background render of the low-poly environment; stash contents shown as a
  scrollable grid matching the in-raid inventory grid's visual language for
  consistency.
- **Raid End screen**: full-screen modal, color-coded by outcome
  (`--state-success` accent for extraction, `--state-danger` accent for
  death), summarizing loot banked or lost.
- **Modals/confirmations**: centered overlay with a dimmed, non-interactive
  backdrop behind them.

## Icons

Simple flat/line-style icons matching the low-poly aesthetic (no
photorealistic icons). Weapon and item icons are rendered icons captured
from the actual 3D models (simple orthographic render-to-texture) rather
than hand-drawn, to guarantee visual consistency with in-world items
without requiring separate 2D art production.

## Feedback & Motion

- State changes that matter for survival (low health, zone closing, low
  ammo) get a subtle color pulse on the relevant HUD element using
  `--state-danger`, not screen-wide flashing effects.
- UI transitions (menu to menu, screen open/close) use short, consistent
  fades/slides (150-200ms) — no bouncy/elastic easing, to match the
  grounded tactical tone.
