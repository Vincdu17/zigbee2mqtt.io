# Internal tool / admin panel

Internal tools optimize for **density, speed, and trust**. Less whitespace than marketing, more rows visible, every action labelled. Trust = explicit destructive confirmations and bulk-action affordances.

## Principles

- **Density**: row height 36–44px (vs. 56–64 in consumer apps). Tabular numerics.
- **Filterable everything**: sticky filter bar above the table with chips that show active filters.
- **Bulk actions**: checkbox column, sticky action bar appears when 1+ rows selected.
- **Side panel, not modal** for editing a record — keeps the table in context.
- **Keyboard**: support `/` to focus search, `j/k` to move row selection, `Enter` to open.
- **No surprises**: destructive actions confirm with a typed-name confirmation.

## Skeleton

```html
<div class="tool">
  <header class="tool__header">
    <div>
      <h1>Customers</h1>
      <p class="tool__sub">2,438 total · 47 new this week</p>
    </div>
    <div class="cluster">
      <button class="btn btn--secondary btn--sm">Export CSV</button>
      <button class="btn btn--primary btn--sm">Add customer</button>
    </div>
  </header>

  <div class="filterbar">
    <input class="input" placeholder="Search by name, email, ID…" style="width: 22rem" />
    <button class="btn btn--secondary btn--sm">Status: Active ×</button>
    <button class="btn btn--secondary btn--sm">Plan: Pro ×</button>
    <button class="btn btn--ghost btn--sm">+ Add filter</button>
    <div style="margin-left: auto" class="cluster">
      <span class="badge">128 results</span>
    </div>
  </div>

  <div class="bulkbar" hidden>
    <span>3 selected</span>
    <div class="cluster">
      <button class="btn btn--ghost btn--sm">Tag</button>
      <button class="btn btn--ghost btn--sm">Export</button>
      <button class="btn btn--ghost btn--sm" style="color: var(--danger-600)">Delete</button>
    </div>
  </div>

  <div class="table-wrap"><!-- dense table --></div>
</div>
```

## CSS

```css
.tool { padding: var(--space-5); display: flex; flex-direction: column; gap: var(--space-4); }
.tool__header { display: flex; justify-content: space-between; align-items: flex-end; gap: var(--space-4); }
.tool__sub    { color: var(--fg-muted); font-size: var(--text-sm); margin-top: var(--space-1); }

.filterbar {
  display: flex; gap: var(--space-2); flex-wrap: wrap; align-items: center;
  padding: var(--space-3) var(--space-4);
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  position: sticky; top: 0; z-index: var(--z-sticky);
}

.bulkbar {
  display: flex; justify-content: space-between; align-items: center;
  padding: var(--space-2) var(--space-4);
  background: var(--brand-subtle);
  border: 1px solid color-mix(in oklch, var(--brand) 30%, transparent);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
}

/* Dense table override */
.tool .table tbody td { padding: var(--space-2) var(--space-3); }
.tool .table thead th { padding: var(--space-2) var(--space-3); }
```

## Side panel (for edit / detail)

```html
<aside class="side-panel" aria-label="Edit customer">
  <header class="side-panel__header">
    <h2>Edit customer</h2>
    <button class="btn btn--icon btn--ghost" aria-label="Close">×</button>
  </header>
  <div class="side-panel__body"><!-- form fields --></div>
  <footer class="side-panel__footer">
    <button class="btn btn--secondary">Cancel</button>
    <button class="btn btn--primary">Save changes</button>
  </footer>
</aside>
```

```css
.side-panel {
  position: fixed; right: 0; top: 0;
  width: min(28rem, 90vw); height: 100vh;
  background: var(--bg-elevated);
  border-left: 1px solid var(--border);
  box-shadow: var(--shadow-xl);
  display: grid; grid-template-rows: auto 1fr auto;
  animation: panel-in var(--duration-normal) var(--ease-out);
  z-index: var(--z-overlay);
}
@keyframes panel-in {
  from { transform: translateX(20px); opacity: 0; }
  to   { transform: translateX(0);    opacity: 1; }
}
.side-panel__header  { padding: var(--space-4) var(--space-5); display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border); }
.side-panel__body    { padding: var(--space-5); overflow-y: auto; display: flex; flex-direction: column; gap: var(--space-4); }
.side-panel__footer  { padding: var(--space-3) var(--space-5); display: flex; justify-content: flex-end; gap: var(--space-2); border-top: 1px solid var(--border); }
```

## Do / don't

- **Do**: show row count and any active filters at all times. Users get lost otherwise.
- **Do**: use `font-variant-numeric: tabular-nums` on every numeric column.
- **Do**: keep the primary action button in the same place on every page (top-right).
- **Do**: confirm destructive actions with typed name ("Type ACME to delete").
- **Don't**: hide useful columns behind a "more" expand. If it's useful, show it.
- **Don't**: use rounded-2xl cards for every row — that's marketing aesthetic. Internal tools want crisp grids.
- **Don't**: rely on color alone for status. Use icon + text + color.
