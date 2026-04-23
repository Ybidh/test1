# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project structure

Three standalone static HTML files — no build system, no framework, no external dependencies:

| File | App name | Description |
|---|---|---|
| `index.html` | EuroStay | Hotel booking with star/city/sort filters |
| `cities.html` | City Explorer | World cities browser with place details |
| `parkpro.html` | ParkPro | Parking management dashboard with map, route, fleet, and rewards tabs |

Each file is entirely self-contained: all CSS is in a `<style>` block, all JavaScript in `<script>` tags at the bottom. There is no build step — open files directly in a browser.

## How to run

Open any HTML file directly in a browser (no server needed):
```
open index.html
open cities.html
open parkpro.html
```

## CSS architecture

All three files use a shared CSS custom property pattern:

- **`:root`** defines the full palette: `--gray-50` through `--gray-800`, `--blue`, `--green`, `--red`, semantic aliases (`--bg`, `--surface`, `--surface-alt`, `--text`, `--text-2`, `--border`, `--shadow`), and layout helpers (`--radius`).
- **`html[data-theme="dark"]`** overrides the gray scale variables (`--gray-50` through `--gray-800`) plus the semantic aliases. Because gray variables are overridden at the root level, any inline style or class that references `var(--gray-*)` automatically adapts without per-element overrides.
- Elements that need dark-specific overrides beyond variable substitution (e.g. `.map-area`, elements with inline `style` attributes) get explicit `html[data-theme="dark"] .selector { ... }` rules.

## Dark mode pattern

All three pages share the same dark mode implementation:

1. Toggle button in the header with id `themeToggle` and class `theme-toggle`
2. JS IIFE that reads `localStorage.getItem('theme')` on load and sets `html.setAttribute('data-theme','dark')` if needed
3. Click handler toggles the attribute and persists with `localStorage.setItem('theme', ...)`
4. CSS variables do the rest — no class toggling on individual elements

When adding new UI elements, use `var(--surface)`, `var(--text)`, `var(--border)` etc. rather than hardcoded hex values so dark mode works automatically.

## JavaScript-generated content and dark mode

`parkpro.html`'s `drawRouteSvg()` generates SVG with hardcoded `fill`/`stroke` attributes that CSS cannot override. It must check the current theme at render time:

```js
const dark = document.documentElement.getAttribute('data-theme') === 'dark';
const trackColor = dark ? '#2a3448' : '#d4dae6';
```

Apply the same pattern to any future JS-generated SVG or canvas drawing.

## ParkPro tab system

`parkpro.html` has five tab views driven by `data-view` attributes on `.nav-tab` buttons: `map`, `detail`, `route`, `fleet`, `rewards`. Tab switching is handled by a single click listener that toggles `.active` and shows/hides `#view-*` sections. The `rewards` tab calls `initRewards()` lazily on first activation.
