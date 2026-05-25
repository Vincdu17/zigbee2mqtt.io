# Dashboard / SaaS layout

The proven pattern: **left sidebar + top bar + main content area with a KPI row and a primary content block (table, chart, list)**.

## Skeleton

```html
<div class="app">
  <aside class="sidebar"><!-- nav from components.md --></aside>
  <div class="app__main">
    <header class="topbar">
      <div class="topbar__crumbs">
        <a href="#">Workspace</a> <span>/</span> <span>Dashboard</span>
      </div>
      <div class="topbar__actions">
        <input class="input topbar__search" placeholder="Search…" />
        <button class="btn btn--primary btn--sm">New report</button>
      </div>
    </header>

    <main class="content">
      <header class="page-header">
        <h1>Dashboard</h1>
        <p class="page-header__sub">Welcome back, Anna. Here's what's happening today.</p>
      </header>

      <section class="kpis">
        <article class="card"><!-- KPI 1 --></article>
        <article class="card"><!-- KPI 2 --></article>
        <article class="card"><!-- KPI 3 --></article>
        <article class="card"><!-- KPI 4 --></article>
      </section>

      <section class="grid-2">
        <article class="card"><!-- Chart --></article>
        <article class="card"><!-- Recent activity --></article>
      </section>

      <section class="card"><!-- Data table from components.md --></section>
    </main>
  </div>
</div>
```

## Layout CSS

```css
.app {
  display: grid;
  grid-template-columns: 240px 1fr;
  min-height: 100vh;
}
.app__main { display: flex; flex-direction: column; min-width: 0; background: var(--bg); }

.topbar {
  display: flex; align-items: center; justify-content: space-between;
  gap: var(--space-4);
  height: 3.5rem;
  padding: 0 var(--space-5);
  background: var(--bg-elevated);
  border-bottom: 1px solid var(--border);
  position: sticky; top: 0; z-index: var(--z-sticky);
}
.topbar__crumbs  { font-size: var(--text-sm); color: var(--fg-muted); display: flex; gap: var(--space-2); align-items: center; }
.topbar__crumbs a{ color: var(--fg-muted); }
.topbar__crumbs span:last-child { color: var(--fg); font-weight: var(--weight-medium); }
.topbar__actions { display: flex; gap: var(--space-2); align-items: center; }
.topbar__search  { width: 16rem; }

.content { padding: var(--space-6) var(--space-5); display: flex; flex-direction: column; gap: var(--space-6); max-width: var(--container-app); width: 100%; margin-inline: auto; }

.page-header h1 { font-size: var(--text-2xl); }
.page-header__sub { color: var(--fg-muted); margin-top: var(--space-2); font-size: var(--text-sm); }

.kpis {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: var(--space-4);
}

@media (max-width: 1024px) {
  .app { grid-template-columns: 1fr; }
  .sidebar { display: none; }       /* swap for a mobile drawer */
  .topbar__search { display: none; }
}
```

## Do / don't

- **Do**: stick to a single h1 per page, use breadcrumbs for context.
- **Do**: align KPI numbers (`font-variant-numeric: tabular-nums`) so they don't wobble.
- **Do**: ensure the sidebar is scrollable independently if the nav is long (`overflow-y: auto`).
- **Don't**: put more than 4 KPIs in the top row — paginate or move secondary ones lower.
- **Don't**: use full-screen width on a 4K monitor; cap content at `--container-app` (1400px).
- **Don't**: use a colored header bar. The header should be `--bg-elevated`, calm.

## Realistic placeholder data

When generating example data: use plausible names (Anna Bell, Marcus Chen), realistic metrics ($48,290 not $1,000,000,000), real-ish dates ("2 hours ago", "Yesterday"), proper plurals.
