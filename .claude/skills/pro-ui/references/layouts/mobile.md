# Mobile-first / responsive app

Design for 375px first. Tap targets ≥ 44×44px. Respect safe areas. Bottom nav for primary navigation; top header for context and one action.

## Skeleton

```html
<div class="m-app">
  <header class="m-header">
    <button class="btn btn--icon btn--ghost" aria-label="Back">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m15 18-6-6 6-6"/></svg>
    </button>
    <h1 class="m-header__title">Inbox</h1>
    <button class="btn btn--icon btn--ghost" aria-label="More">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="5" r="1"/><circle cx="12" cy="12" r="1"/><circle cx="12" cy="19" r="1"/></svg>
    </button>
  </header>

  <main class="m-main">
    <ul class="m-list">
      <li class="m-list__item">
        <div class="avatar">JD</div>
        <div class="m-list__body">
          <div class="m-list__title">Jane Doe</div>
          <div class="m-list__sub">Re: Q3 planning offsite</div>
        </div>
        <div class="m-list__meta">2:14 PM</div>
      </li>
      <!-- … -->
    </ul>
  </main>

  <nav class="m-nav" aria-label="Primary">
    <a href="#" class="m-nav__item m-nav__item--active">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m3 9 9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/></svg>
      <span>Home</span>
    </a>
    <a href="#" class="m-nav__item">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
      <span>Search</span>
    </a>
    <a href="#" class="m-nav__item">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 8v8M8 12h8"/></svg>
      <span>New</span>
    </a>
    <a href="#" class="m-nav__item">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0 1 16 0"/></svg>
      <span>Me</span>
    </a>
  </nav>
</div>
```

## CSS

```css
.m-app {
  display: grid;
  grid-template-rows: auto 1fr auto;
  min-height: 100dvh;          /* dynamic viewport for mobile safari */
  max-width: 480px;            /* simulate phone in browser; remove on real phone */
  margin-inline: auto;
  background: var(--bg);
}

.m-header {
  position: sticky; top: 0; z-index: var(--z-sticky);
  display: grid;
  grid-template-columns: 2.75rem 1fr 2.75rem;
  align-items: center;
  height: 3.5rem;
  padding: 0 var(--space-2);
  padding-top: env(safe-area-inset-top);
  background: color-mix(in oklch, var(--bg-elevated) 90%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}
.m-header__title { text-align: center; font-size: var(--text-md); font-weight: var(--weight-semibold); }

.m-main { overflow-y: auto; padding-bottom: var(--space-5); }

.m-list { list-style: none; padding: 0; }
.m-list__item {
  display: grid;
  grid-template-columns: 2.5rem 1fr auto;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--border);
  min-height: 4.5rem;          /* comfortable tap target */
}
.m-list__title { font-weight: var(--weight-medium); font-size: var(--text-sm); }
.m-list__sub   { color: var(--fg-muted); font-size: var(--text-sm); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.m-list__meta  { font-size: var(--text-xs); color: var(--fg-subtle); }

.m-nav {
  position: sticky; bottom: 0;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  background: var(--bg-elevated);
  border-top: 1px solid var(--border);
  padding-bottom: env(safe-area-inset-bottom);
}
.m-nav__item {
  display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
  padding: var(--space-2) 0 var(--space-2);
  min-height: 3.5rem;           /* tap target */
  color: var(--fg-subtle);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  text-decoration: none;
}
.m-nav__item--active { color: var(--brand); }
.m-nav__item:active  { background: var(--bg-hover); }   /* tap feedback */
```

## Do / don't

- **Do**: use `100dvh`, not `100vh`, on iOS Safari to handle the URL bar.
- **Do**: respect `env(safe-area-inset-top/bottom)` on notched devices.
- **Do**: tap targets ≥ 44×44 (Apple HIG) / 48×48 (Material).
- **Do**: prefer bottom nav for primary actions — thumbs reach the bottom.
- **Don't**: rely on hover. Use `:active` for tap feedback.
- **Don't**: place destructive actions where Back lives. People misfire.
- **Don't**: use horizontal scrolling carousels for primary content — they hide it.
