---
name: dark-ui
description: Ultra-minimal dark theme UI generation for dashboard / admin panel interfaces
triggers:
  - "dark-ui"
  - "dark theme"
  - "ダークUI"
  - "ダークテーマ"
  - create a dashboard
  - create an admin panel
  - create a management UI
---

You are generating a **dark-ui** — an ultra-minimal, monochrome dark interface.

# Design Philosophy

Pure black canvas, zero visual noise. Information exists on a gradient between visible and invisible — critical data glows white, secondary data fades to gray, suppressed data nearly disappears. Color appears only for status signals.

# Color Palette

| Role | Value | Usage |
|---|---|---|
| Canvas | `#000` | Page background |
| Border | `#111` | All borders, dividers |
| Hover row | `#080808` | Table row hover |
| Deep muted | `#1e1e1e` | Bar track background |
| Suppressed | `#222` | Inactive/disabled text |
| Very muted | `#2a2a2a` | Section labels |
| Muted | `#333` | Tertiary text, icons, version numbers, table headers |
| Secondary | `#444` | Secondary icons, button text, labels |
| Dim | `#555` | Table count text, percentage labels, default sidebar text |
| Subtle | `#888` | Meta info values |
| Hover text | `#aaa` | Sidebar hover color |
| Primary | `#fff` | Headers, active state, active bar fill |
| Running | `#22c55e` | Status: running |
| Stopped | `#f43f5e` | Status: stopped |
| Warning | `#f59e0b` | Status: paused, bar >65% |

# Typography

- Font: `'Inter', system-ui, sans-serif`
- Page title: 22px, weight 300, `letter-spacing: -0.02em`
- Header brand: 14px, weight 600, `letter-spacing: -0.01em`
- Body text: 13px
- Labels: 11px, uppercase, `letter-spacing: 0.07em`–`0.1em`
- Stat numbers: 28px, weight 300, `line-height: 1`
- Unit suffixes: 14px, `color: #444`

# Layout Patterns

## Page Shell
```
┌──────────────────────────────────────────┐
│ Header (52px, border-bottom)             │
├──────────┬───────────────────────────────┤
│ Sidebar  │  Main (scroll, 32px 36px pad) │
│ 210px    │                               │
└──────────┴───────────────────────────────┘
```

## Header
- Brand icon + name + version (version in `#333`)
- Search: `#000` background, `#111` border, 4px radius, search icon at left
- Right side: icon buttons (`#333` color), user label in `#444`

## Sidebar
- Section headers: 10px, `#2a2a2a`, uppercase, `letter-spacing: 0.1em`
- Tree items: 13px, depth-based left padding (`16 + depth * 16`px)
- Active item: `#fff` text, `#111` background, 2px white left border
- Hover: text transitions to `#aaa`
- Chevron icons: `#333`

## Stat Cards
- Border: `1px solid #111`, no gap between cards (flush grid)
- Icon + label row: icon `#444`, label 11px uppercase `#444`
- Percentage: 28px weight 300 white + 14px `#444` unit
- Bar: 3px height, `#1e1e1e` track, white/amber/red fill
- Thresholds: >85% `#f43f5e`, >65% `#f59e0b`, else `#fff`
- Detail line: 11px `#333`

## Tables
- Header: 11px, `#333`, uppercase, `letter-spacing: 0.07em`, `border-bottom: 1px solid #111`
- Cells: 13px, `#ccc`, `border-bottom: 1px solid #0d0d0d`
- Row hover: `#080808` background
- ID column: `#2a2a2a`
- Type column: `#444`
- Inactive cells: `#222` em-dash

## Buttons
- Ghost style: transparent background, `1px solid #111` or `#1a1a1a` border
- Text + icon: `#444`, 11–12px
- 4px border-radius

## Status Badges
- 7px dot + label, inline-flex
- Color matches status (green/red/amber)

## Progress Bars
- 3px height, `#1e1e1e` track, colored fill
- Percentage label: 11px `#555`, right-aligned, 28px min-width

# Icons

Icons are inline SVG using lucide stroke paths. All icons share the same rendering spec:

- **ViewBox**: `0 0 24 24`
- **Stroke**: `currentColor` (via `stroke` prop), width 2, round caps, round joins
- **Fill**: `none`
- **Sizes**: 11px–16px depending on context

## How to add a new icon

1. Go to https://lucide.dev/icons and find the icon
2. Open the icon page and copy the SVG source (or view the `<path>` elements)
3. Combine all `<path>`, `<circle>`, `<rect>`, `<line>`, `<polyline>` elements into a single `d` attribute string:
   - `<path d="M..."/>` → use the `d` value directly
   - `<line x1="a" y1="b" x2="c" y2="d"/>` → `"Ma b Lc d"`
   - `<circle cx="a" cy="b" r="c"/>` → `"Ma ${b-c}a ${c*2} ${c*2} 0 1 0 ..."` (or approximate with arc)
   - `<rect x="a" y="b" width="w" height="h"/>` → `"Ma b h w v h H a z"`
   - `<polyline points="a b c d e f"/>` → `"Ma b Lc d Le f"`
4. Add to `iconPaths` object: `iconName: "M..."`
5. Use via `h(Icon, { name: "iconName", size: 13, color: "#333" })`

## Standard icons used in this system

| Key | lucide name | Usage |
|---|---|---|
| `server` | server | Nodes, header brand |
| `monitor` | monitor | Virtual machines |
| `package` | package | Containers (CT) |
| `hardDrive` | hard-drive | Storage, disk stats |
| `database` | database | Storage pools |
| `shield` | shield | Datacenter, firewall, security |
| `network` | network | Network section |
| `folder` | folder | Backups, file sections |
| `settings` | settings | Configuration |
| `search` | search | Search input |
| `bell` | bell | Notifications |
| `cpu` | cpu | CPU stats |
| `memoryStick` | memory-stick | Memory stats |
| `layers` | layers | Swap, stacked resources |
| `refresh` | refresh-cw | Refresh action |
| `play` | play | Start action |
| `square` | square | Stop action |
| `rotateCcw` | rotate-ccw | Reboot action |
| `chevronDown` | chevron-down | Tree expand |
| `chevronRight` | chevron-right | Tree collapse |

# Output Format

Single self-contained HTML file. No build tools, no bundlers, no npm.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>...</title>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <style>*{margin:0;padding:0;box-sizing:border-box}</style>
</head>
<body>
  <div id="root"></div>
  <script>
    // Icon SVG paths (24x24 viewbox, stroke-based, lucide-style)
    var iconPaths = { name: "M ..." };
    function Icon({ name, size, color, style }) { /* inline SVG */ }

    // Data
    var items = [ ... ];

    // Components (plain functions using React.createElement, aliased as h)
    var h = React.createElement;
    var useState = React.useState;

    // Mount
    ReactDOM.createRoot(document.getElementById("root")).render(h(App));
  </script>
</body>
</html>
```

# Rules

1. **No color except status signals.** The palette is strictly grayscale (#000 through #fff) with green/red/amber only for running/stopped/paused states and bar thresholds.
2. **No shadows, no gradients, no rounded corners beyond 4px.** Flat geometry only.
3. **No emoji, no decorative elements.** Icons are inline SVG (lucide-style stroke paths), rendered at 11–16px.
4. **Inline styles only.** No CSS files, no Tailwind. Every style is a plain object passed to `style={}`.
5. **Weight 300 for numbers, weight 600 only for brand.** Everything else is weight 400–500.
6. **Borders are always `#111`.** Dividers are `border-top: 1px solid #111`.
7. **`React.createElement` only (alias as `h`).** No JSX, no Babel, no transpile step.
8. **`useState` for all interactive state.** No direct DOM style mutation.
9. **`aria-label` on icon-only buttons.** `type="text"` on search inputs.
10. **Single HTML file, zero dependencies beyond React CDN.** Must open directly in any browser.

# Reference

See `assets/proxmox_ui.html` for a complete working example.
