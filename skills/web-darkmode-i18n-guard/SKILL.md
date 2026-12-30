---
name: web-darkmode-i18n-guard
description: >-
  Quality checklist and implementation guardrails for modern dark mode,
  multi-language SSG/SPA locale persistence, and SaaS landing page structure.
  Use when designing or fixing dark themes, adding theme switchers, debugging
  locale snap-back bugs across shared routes, or building overseas SaaS landing pages.
---

# Web Dark Mode, i18n Persistence & SaaS Landing Guard

## 1. Neutral Charcoal Dark Mode (No Muddy Color-Tinted Blacks)

1. **Use Neutral Base Tokens**: Anchor dark mode on neutral charcoal / Zinc tones rather than tinting every background, border, and muted text with the brand hue (e.g., avoid muddy dark-green `#07110d` canvases).
   - Recommended baseline tokens:
     - Canvas `--bg`: `#09090b`
     - Card `--surface`: `#111114`
     - Elevated / Menu `--surface-elevated`: `#1c1c21`
     - Active tab / control contrast: `#27272a` with subtle border `rgba(255, 255, 255, 0.12)`
     - Hairline borders: `rgba(255, 255, 255, 0.08)`
     - Primary / Secondary / Muted text: `#f4f4f5` / `#a1a1aa` / `#71717a`
   - Reserve the brand accent color (e.g., `#22c55e`) for primary CTAs, active indicators, and key metrics.
2. **Eliminate Hardcoded Light Leaks**:
   - Before finishing any dark-mode change, search `src/` for hardcoded hex colors (`#[0-9a-fA-F]{3,6}`), especially `#fff`/`#ffffff`, white chat/phone mockups, comparison cards, and bright neutral progress bars.
   - Convert embedded product previews (e.g., WhatsApp phone mockups) to semantic CSS variables so they render natively in dark mode (e.g., dark screen `#0b141a`, header `#1f2c34`, bubble `#202c33`, link `#53bdeb`) and classic light mode when toggled.
3. **3-Mode Switcher & Zero-FOUC Init**:
   - Support `dark` / `light` / `system` (default `dark` when requested), persisting selection in `localStorage` and listening to `prefers-color-scheme: dark` when in `system` mode.
   - Set the default `data-theme="dark"` on `<html>` and include a tiny inline `<script>` in `index.html` to apply the stored theme before first paint. Preserve `data-theme` during SSG prerendering.

## 2. Multi-Language SSG/SPA Persistence (Prevent Locale Snap-Back)

1. **Never Hardcode `locale="en"` on Shared Inner Routes**:
   - When a site has localized homepages (`/`, `/en/`, `/zh-tw/`, `/es/`, `/pt-br/`) plus shared tool/guide/legal routes (`/tools/...`), persist the user's selected locale in `localStorage` (e.g., `preferredLocale`).
   - On localized homepages, update `preferredLocale` from the URL; on shared inner routes, read `preferredLocale` so navigation chrome, anchors (`${homePath}#pricing`), and interactive tool UIs stay in the user's chosen language instead of snapping back to English.
2. **SEO Safety**: Keep pre-rendered SSG HTML canonical and hreflang tags intact on each URL while applying client-side `preferredLocale` only for interactive chrome/tools when navigating across routes.

## 3. SaaS Landing Page Visual Discipline

- Keep landing pages product-led rather than article-heavy: lead with a concise headline, single primary CTA, and an interactive product stage preview; follow with structured capability comparison, visual bento cards, pricing (USD-default with optional currency toggle when targeting global + CN users), and compact tool links.
- Verify dark mode, light mode, active tab contrast, and cross-route language persistence in a real browser after every change.
