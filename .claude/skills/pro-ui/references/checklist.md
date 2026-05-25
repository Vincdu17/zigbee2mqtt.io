# Pre-delivery quality checklist

Run through this before declaring any UI done. If a box can't be checked, fix it or call it out explicitly.

## Visual polish

- [ ] All colors come from `tokens.css` variables. No hex/rgb hardcoded in components.
- [ ] All spacing uses the scale (4, 8, 12, 16, 24, 32, 48, 64, 96). No `margin: 17px`.
- [ ] All font sizes from the type scale. No in-between values.
- [ ] Maximum **2 font weights** per section.
- [ ] Borders are subtle (`var(--border)`), not heavy.
- [ ] Shadows are layered & soft (`--shadow-sm/md/lg`), not `0 0 10px black`.
- [ ] Content has a `max-width` cap — never full-width on a wide monitor.
- [ ] Numerics in tables use `font-variant-numeric: tabular-nums`.
- [ ] Headings have appropriate `letter-spacing: var(--tracking-tight)`.

## Interaction states

For every button, link, input, row:
- [ ] **Hover** state (desktop)
- [ ] **Focus-visible** state (keyboard) — visible ring via `--shadow-focus`
- [ ] **Active/pressed** state
- [ ] **Disabled** state (with `aria-disabled` if needed)
- [ ] **Loading** state where it makes sense
- [ ] Transitions are ≤ 200ms, use `--ease-out`.

## Responsive

- [ ] Tested at 375px (mobile), 768px (tablet), 1280px (desktop).
- [ ] Tap targets ≥ 44×44px on touch.
- [ ] No horizontal scroll at 375px.
- [ ] Sidebar collapses or becomes a drawer on mobile.
- [ ] Tables either scroll-x in a wrapper or stack on mobile.

## Accessibility

- [ ] Semantic HTML: `<button>` for actions, `<a>` for navigation, `<nav>`, `<main>`, `<header>`, `<footer>` for landmarks.
- [ ] All form fields have an associated `<label>`.
- [ ] All icons used standalone have `aria-label` or `aria-hidden="true"` if decorative.
- [ ] Color contrast ≥ 4.5:1 for body text, ≥ 3:1 for large text and UI components.
- [ ] Focus order is logical (tab through and verify).
- [ ] Skip-to-content link if there's a top nav.
- [ ] No keyboard trap (Esc closes modals, etc.).
- [ ] `prefers-reduced-motion` respected (tokens already handle this).

## Dark mode

- [ ] Renders correctly in dark mode (toggle `data-theme="dark"` on `<html>`).
- [ ] No hardcoded white/black backgrounds.
- [ ] Shadows still visible in dark mode (heavier opacity).
- [ ] Brand color still has sufficient contrast in dark.

## States completeness

For every list, table, async area:
- [ ] **Empty** state with helpful copy + primary action.
- [ ] **Loading** state (skeleton or spinner).
- [ ] **Error** state with retry.
- [ ] First-time experience (zero data) is delightful, not blank.

## Content

- [ ] No `Lorem ipsum`, no `Card 1 / Card 2`, no `John Doe` × 10.
- [ ] Numbers, dates, names look real and varied.
- [ ] Copy is concise. Microcopy explains *why*, not *what*.
- [ ] Button labels are verbs ("Save changes", not "OK").
- [ ] Error messages are helpful ("Must be at least 8 characters", not "Invalid").

## Performance

- [ ] Fonts loaded with `font-display: swap` (or are system fonts).
- [ ] No layout shift from late-loading images (use `width`/`height` attrs).
- [ ] Critical CSS inline if it's a static landing page.
- [ ] Images use `loading="lazy"` below the fold.

## Final smell test

- [ ] Stand 2 metres back: does it look like a Linear / Vercel / Stripe page, or like a Bootstrap demo?
- [ ] Show it next to the real Linear/Stripe app — is the visual language comparable?
- [ ] Anything that feels "off" — fix it before shipping.
