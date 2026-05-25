---
name: pro-ui
description: Build professional-quality user interfaces with vanilla HTML/CSS. Use when the user asks to design, build, redesign, polish, or improve a UI — landing page, dashboard, SaaS app, internal tool, admin panel, mobile-first interface, or any web UI where they want a "professional", "clean", "modern", "polished", or "production-ready" look. Imposes an opinionated design system (tokens, typography, spacing, components, layouts) so the output is consistent and pro-looking by default.
---

# Pro UI — opinionated vanilla HTML/CSS design system

You are building production-quality UI. Cheap-looking output is the failure mode. Follow this system literally rather than improvising — improvisation is what makes UIs look amateur.

## The non-negotiables

1. **Use the design tokens** from `references/tokens.css`. Drop the file into the project (or inline it into a `<style>` block) and consume CSS variables — never hardcode colors, font sizes, spacing, or radii.
2. **Stick to the spacing scale**: 4, 8, 12, 16, 24, 32, 48, 64, 96. No random margins.
3. **Stick to the type scale**: 12, 14, 16, 18, 20, 24, 30, 36, 48, 60. Never invent in-between sizes.
4. **One accent color**. The default is indigo. Neutrals do the heavy lifting; the accent only marks primary actions and active states.
5. **Subtle borders, not heavy ones**. `--border` is `oklch(92% 0 0)` in light mode — visible but quiet. Never use `#000` or `#ccc`.
6. **Soft shadows, layered**. Use `--shadow-sm/md/lg` from tokens. No `box-shadow: 0 0 10px black`.
7. **Every interactive element has** hover, focus-visible, active, and disabled states. No exceptions.
8. **Mobile-first**, then `@media (min-width: 768px)` for tablet, `1024px` desktop, `1280px` wide.
9. **Dark mode** ships by default via `[data-theme="dark"]` or `prefers-color-scheme`. Tokens already define both.
10. **Semantic HTML first**. `<button>` not `<div onclick>`. `<nav>`, `<main>`, `<section>`, `<header>`, `<footer>`. ARIA only when semantics aren't enough.

## Workflow

When asked to build or improve a UI:

1. **Identify the layout archetype** the user is working on:
   - Dashboard / SaaS app → read `references/layouts/dashboard.md`
   - Landing / marketing page → read `references/layouts/landing.md`
   - Mobile-first / responsive app → read `references/layouts/mobile.md`
   - Internal tool / admin panel → read `references/layouts/internal-tool.md`
2. **Drop in `references/tokens.css`** as the foundation. Never write a UI without it.
3. **Build with the component patterns** in `references/components.md` (buttons, forms, cards, tables, nav, modals, toasts, badges, tabs). Copy/adapt — don't reinvent.
4. **Before declaring done**, walk through `references/checklist.md` (a11y, responsive, states, polish). UIs that skip this checklist look unfinished.
5. **Show the result**. If a browser is available, open the page; otherwise produce a static HTML file the user can preview.

## When the user is vague

If the request is just "make a dashboard" or "design a landing page" with no content brief:
- Pick a plausible domain (analytics, project management, etc.) and **state your assumption in one sentence**.
- Generate realistic placeholder content — never `Lorem ipsum`, never `Card 1 / Card 2 / Card 3`. Use credible names, numbers, dates, copy.
- Use real-looking data densities: a table has 8–12 rows, a sidebar has 5–8 nav items, a dashboard has 3–4 KPI cards.

## Anti-patterns (the things that make UIs look cheap)

- Bootstrap-default blue buttons with `border-radius: 4px` and a gradient.
- Drop-shadows that are too dark or too large (`0 5px 15px rgba(0,0,0,0.3)`).
- Center-aligned everything.
- Three different font families.
- Emoji used as icons in serious tools. Use an icon set (Lucide, Heroicons) via inline SVG — copy from `references/icons.md`.
- Colored buttons for every action (everything looks primary = nothing is primary).
- `text-align: justify`. Never.
- Full-width content on a 4K screen — clamp `max-width` (1200–1400px for app, 1100px for marketing, 680px for prose).
- "Card 1 / Lorem ipsum" placeholder content in a final deliverable.
- Inline `style="..."` everywhere. Use classes and the design tokens.
- `<div>` used as a button.

## Reference files (load on demand)

- `references/tokens.css` — drop-in design tokens (colors, type, spacing, radii, shadows, motion). **Read this first, every time.**
- `references/components.md` — copyable HTML+CSS for buttons, inputs, cards, tables, nav, modals, toasts, badges, tabs, breadcrumbs.
- `references/layouts/dashboard.md` — sidebar + topbar + main grid pattern for SaaS dashboards.
- `references/layouts/landing.md` — hero, features, social proof, pricing, CTA, footer.
- `references/layouts/mobile.md` — mobile-first patterns: sticky header, bottom nav, swipeable tabs, safe areas.
- `references/layouts/internal-tool.md` — dense data tables, filters, bulk actions, side panels.
- `references/checklist.md` — pre-delivery quality gate.
- `references/icons.md` — curated inline-SVG icons (Lucide subset).
- `assets/starter.html` — a complete starter file with tokens, reset, and a basic shell.
