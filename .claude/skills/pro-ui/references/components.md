# Components — copyable HTML+CSS

All components consume tokens from `tokens.css`. Copy verbatim, adapt class names if needed.

---

## Buttons

```html
<button class="btn btn--primary">Save changes</button>
<button class="btn btn--secondary">Cancel</button>
<button class="btn btn--ghost">View details</button>
<button class="btn btn--danger">Delete</button>
<button class="btn btn--primary" disabled>Loading…</button>
```

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  height: 2.25rem;          /* 36 */
  padding: 0 var(--space-4);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  white-space: nowrap;
  transition: background var(--duration-fast) var(--ease-out),
              color var(--duration-fast) var(--ease-out),
              border-color var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out);
  user-select: none;
}
.btn:disabled { opacity: 0.5; pointer-events: none; }
.btn--sm { height: 1.875rem; padding: 0 var(--space-3); font-size: var(--text-xs); }
.btn--lg { height: 2.75rem; padding: 0 var(--space-5); font-size: var(--text-base); }

/* Variants */
.btn--primary {
  background: var(--brand);
  color: var(--fg-on-accent);
}
.btn--primary:hover  { background: var(--brand-hover); }
.btn--primary:active { background: var(--brand-active); }

.btn--secondary {
  background: var(--bg-elevated);
  color: var(--fg);
  border: 1px solid var(--border);
}
.btn--secondary:hover  { background: var(--bg-hover); }
.btn--secondary:active { background: var(--bg-active); }

.btn--ghost {
  background: transparent;
  color: var(--fg-muted);
}
.btn--ghost:hover  { background: var(--bg-hover); color: var(--fg); }
.btn--ghost:active { background: var(--bg-active); }

.btn--danger {
  background: var(--danger-500);
  color: var(--neutral-0);
}
.btn--danger:hover { background: var(--danger-600); }

/* Icon-only */
.btn--icon { width: 2.25rem; padding: 0; }
.btn--icon svg { width: 1rem; height: 1rem; }
```

---

## Inputs & form fields

```html
<div class="field">
  <label class="field__label" for="email">Email</label>
  <input class="input" id="email" type="email" placeholder="you@example.com" />
  <p class="field__hint">We'll never share your email.</p>
</div>

<div class="field field--error">
  <label class="field__label" for="pw">Password</label>
  <input class="input" id="pw" type="password" aria-invalid="true" />
  <p class="field__error">Must be at least 8 characters.</p>
</div>
```

```css
.field { display: flex; flex-direction: column; gap: var(--space-2); }
.field__label {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  color: var(--fg);
}
.field__hint  { font-size: var(--text-xs); color: var(--fg-muted); }
.field__error { font-size: var(--text-xs); color: var(--danger-600); }

.input, .textarea, .select {
  width: 100%;
  height: 2.25rem;
  padding: 0 var(--space-3);
  background: var(--bg-elevated);
  color: var(--fg);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  transition: border-color var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out);
}
.input::placeholder { color: var(--fg-subtle); }
.input:hover, .textarea:hover, .select:hover { border-color: var(--border-strong); }
.input:focus, .textarea:focus, .select:focus {
  outline: none;
  border-color: var(--brand);
  box-shadow: var(--shadow-focus);
}
.input:disabled { background: var(--bg-muted); color: var(--fg-subtle); cursor: not-allowed; }
.textarea { height: auto; padding: var(--space-3); min-height: 6rem; line-height: var(--leading-normal); }

.field--error .input,
.field--error .textarea,
.field--error .select { border-color: var(--danger-500); }

/* Checkbox / radio */
.checkbox, .radio {
  width: 1rem; height: 1rem;
  accent-color: var(--brand);
  cursor: pointer;
}
```

---

## Cards

```html
<article class="card">
  <header class="card__header">
    <h3 class="card__title">Monthly revenue</h3>
    <button class="btn btn--ghost btn--sm">View report</button>
  </header>
  <div class="card__body">
    <p class="metric">$48,290</p>
    <p class="metric__delta metric__delta--up">+12.4% vs last month</p>
  </div>
</article>
```

```css
.card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xs);
  overflow: hidden;
}
.card__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-4) var(--space-5);
  border-bottom: 1px solid var(--border);
}
.card__title { font-size: var(--text-sm); font-weight: var(--weight-medium); color: var(--fg-muted); }
.card__body  { padding: var(--space-5); }
.card__footer{
  padding: var(--space-3) var(--space-5);
  border-top: 1px solid var(--border);
  background: var(--bg-muted);
}

.metric {
  font-size: var(--text-3xl);
  font-weight: var(--weight-semibold);
  letter-spacing: var(--tracking-tight);
}
.metric__delta {
  margin-top: var(--space-2);
  font-size: var(--text-sm);
  color: var(--fg-muted);
}
.metric__delta--up   { color: var(--success-600); }
.metric__delta--down { color: var(--danger-600); }
```

---

## Tables

```html
<div class="table-wrap">
  <table class="table">
    <thead>
      <tr>
        <th>Name</th><th>Status</th><th>Plan</th><th class="num">MRR</th><th></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><div class="user">
          <span class="avatar">AB</span>
          <div><div class="user__name">Anna Bell</div>
          <div class="user__sub">anna@acme.co</div></div>
        </div></td>
        <td><span class="badge badge--success">Active</span></td>
        <td>Pro</td>
        <td class="num">$129</td>
        <td class="actions">
          <button class="btn btn--ghost btn--sm">Edit</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
.table-wrap {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
}
.table { width: 100%; border-collapse: collapse; font-size: var(--text-sm); }
.table thead th {
  text-align: left;
  font-weight: var(--weight-medium);
  color: var(--fg-muted);
  padding: var(--space-3) var(--space-4);
  background: var(--bg-muted);
  border-bottom: 1px solid var(--border);
  font-size: var(--text-xs);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
}
.table tbody td {
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--border);
  vertical-align: middle;
}
.table tbody tr:last-child td { border-bottom: none; }
.table tbody tr:hover { background: var(--bg-hover); }
.table .num { text-align: right; font-variant-numeric: tabular-nums; }
.table .actions { text-align: right; }

.user { display: flex; align-items: center; gap: var(--space-3); }
.user__name { font-weight: var(--weight-medium); color: var(--fg); }
.user__sub  { font-size: var(--text-xs); color: var(--fg-muted); }
.avatar {
  display: inline-flex; align-items: center; justify-content: center;
  width: 2rem; height: 2rem;
  border-radius: var(--radius-full);
  background: var(--brand-subtle);
  color: var(--brand);
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
}
```

---

## Badges

```html
<span class="badge">Default</span>
<span class="badge badge--success">Active</span>
<span class="badge badge--warning">Pending</span>
<span class="badge badge--danger">Failed</span>
<span class="badge badge--info">New</span>
```

```css
.badge {
  display: inline-flex; align-items: center; gap: var(--space-1);
  height: 1.375rem;
  padding: 0 var(--space-2);
  border-radius: var(--radius-full);
  background: var(--bg-muted);
  color: var(--fg-muted);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  border: 1px solid var(--border);
}
.badge::before {
  content: ""; width: 0.375rem; height: 0.375rem;
  border-radius: var(--radius-full);
  background: currentColor; opacity: 0.7;
}
.badge--success { color: var(--success-600); background: color-mix(in oklch, var(--success-500) 12%, transparent); border-color: color-mix(in oklch, var(--success-500) 25%, transparent); }
.badge--warning { color: var(--warning-600); background: color-mix(in oklch, var(--warning-500) 15%, transparent); border-color: color-mix(in oklch, var(--warning-500) 30%, transparent); }
.badge--danger  { color: var(--danger-600);  background: color-mix(in oklch, var(--danger-500) 12%, transparent);  border-color: color-mix(in oklch, var(--danger-500) 25%, transparent); }
.badge--info    { color: var(--info-500);    background: color-mix(in oklch, var(--info-500) 12%, transparent);    border-color: color-mix(in oklch, var(--info-500) 25%, transparent); }
```

---

## Top navigation

```html
<header class="topnav">
  <div class="topnav__brand">
    <svg class="topnav__logo" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 12l9-9 9 9-9 9z"/></svg>
    <span>Acme</span>
  </div>
  <nav class="topnav__links">
    <a href="#" class="topnav__link topnav__link--active">Dashboard</a>
    <a href="#" class="topnav__link">Projects</a>
    <a href="#" class="topnav__link">Reports</a>
  </nav>
  <div class="topnav__actions">
    <button class="btn btn--ghost btn--sm">Search</button>
    <button class="btn btn--primary btn--sm">Invite</button>
  </div>
</header>
```

```css
.topnav {
  display: flex; align-items: center; gap: var(--space-6);
  height: 3.5rem;
  padding: 0 var(--space-5);
  background: var(--bg-elevated);
  border-bottom: 1px solid var(--border);
}
.topnav__brand { display: flex; align-items: center; gap: var(--space-2); font-weight: var(--weight-semibold); }
.topnav__logo  { width: 1.25rem; height: 1.25rem; color: var(--brand); }
.topnav__links { display: flex; gap: var(--space-1); flex: 1; }
.topnav__link  {
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  font-size: var(--text-sm); font-weight: var(--weight-medium);
  color: var(--fg-muted); text-decoration: none;
}
.topnav__link:hover { background: var(--bg-hover); color: var(--fg); text-decoration: none; }
.topnav__link--active { color: var(--fg); background: var(--bg-muted); }
.topnav__actions { display: flex; gap: var(--space-2); }
```

---

## Sidebar

```html
<aside class="sidebar">
  <div class="sidebar__brand">Acme</div>
  <nav class="sidebar__nav">
    <a href="#" class="sidebar__item sidebar__item--active">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="9"/><rect x="14" y="3" width="7" height="5"/><rect x="14" y="12" width="7" height="9"/><rect x="3" y="16" width="7" height="5"/></svg>
      Dashboard
    </a>
    <a href="#" class="sidebar__item">Projects</a>
    <a href="#" class="sidebar__item">Team</a>
    <div class="sidebar__group">Settings</div>
    <a href="#" class="sidebar__item">Billing</a>
    <a href="#" class="sidebar__item">Account</a>
  </nav>
</aside>
```

```css
.sidebar {
  width: 240px;
  height: 100vh;
  padding: var(--space-4) var(--space-3);
  background: var(--bg-elevated);
  border-right: 1px solid var(--border);
  display: flex; flex-direction: column; gap: var(--space-4);
}
.sidebar__brand { font-weight: var(--weight-semibold); padding: 0 var(--space-3); }
.sidebar__nav   { display: flex; flex-direction: column; gap: 2px; }
.sidebar__group {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  color: var(--fg-subtle);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
  padding: var(--space-4) var(--space-3) var(--space-1);
}
.sidebar__item {
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  color: var(--fg-muted);
  text-decoration: none;
}
.sidebar__item:hover { background: var(--bg-hover); color: var(--fg); text-decoration: none; }
.sidebar__item--active { background: var(--bg-active); color: var(--fg); font-weight: var(--weight-medium); }
```

---

## Modal / Dialog

```html
<div class="modal" role="dialog" aria-modal="true" aria-labelledby="m-title">
  <div class="modal__backdrop"></div>
  <div class="modal__panel">
    <header class="modal__header">
      <h2 id="m-title" class="modal__title">Delete project?</h2>
    </header>
    <div class="modal__body">
      <p>This action cannot be undone. All data linked to <strong>Project Atlas</strong> will be permanently removed.</p>
    </div>
    <footer class="modal__footer">
      <button class="btn btn--secondary">Cancel</button>
      <button class="btn btn--danger">Delete project</button>
    </footer>
  </div>
</div>
```

```css
.modal { position: fixed; inset: 0; z-index: var(--z-modal); display: grid; place-items: center; padding: var(--space-4); }
.modal__backdrop { position: absolute; inset: 0; background: oklch(0% 0 0 / 0.4); backdrop-filter: blur(2px); }
.modal__panel {
  position: relative;
  width: 100%; max-width: 28rem;
  background: var(--bg-elevated);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xl);
  border: 1px solid var(--border);
  animation: modal-in var(--duration-normal) var(--ease-out);
}
@keyframes modal-in {
  from { opacity: 0; transform: translateY(8px) scale(0.98); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}
.modal__header { padding: var(--space-5) var(--space-5) var(--space-2); }
.modal__title  { font-size: var(--text-lg); }
.modal__body   { padding: var(--space-2) var(--space-5) var(--space-4); color: var(--fg-muted); font-size: var(--text-sm); }
.modal__footer { padding: var(--space-4) var(--space-5); display: flex; justify-content: flex-end; gap: var(--space-2); border-top: 1px solid var(--border); }
```

---

## Toast / Notification

```html
<div class="toast toast--success" role="status">
  <svg class="toast__icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 6 9 17l-5-5"/></svg>
  <div class="toast__body">
    <div class="toast__title">Saved</div>
    <div class="toast__desc">Your changes have been published.</div>
  </div>
  <button class="btn btn--ghost btn--sm">Dismiss</button>
</div>
```

```css
.toast {
  display: flex; align-items: flex-start; gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  min-width: 20rem; max-width: 28rem;
}
.toast__icon  { flex-shrink: 0; margin-top: 2px; }
.toast__title { font-size: var(--text-sm); font-weight: var(--weight-medium); }
.toast__desc  { font-size: var(--text-sm); color: var(--fg-muted); }
.toast--success .toast__icon { color: var(--success-600); }
.toast--danger  .toast__icon { color: var(--danger-600); }
.toast--warning .toast__icon { color: var(--warning-600); }
```

---

## Tabs

```html
<div class="tabs" role="tablist">
  <button class="tab tab--active" role="tab" aria-selected="true">Overview</button>
  <button class="tab" role="tab">Activity</button>
  <button class="tab" role="tab">Settings</button>
</div>
```

```css
.tabs { display: flex; gap: var(--space-1); border-bottom: 1px solid var(--border); }
.tab {
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-sm); font-weight: var(--weight-medium);
  color: var(--fg-muted);
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  transition: color var(--duration-fast), border-color var(--duration-fast);
}
.tab:hover { color: var(--fg); }
.tab--active { color: var(--fg); border-bottom-color: var(--brand); }
```

---

## Empty / Loading / Error states

Every list, table, and data view needs three states. Don't ship without them.

```html
<div class="state">
  <svg class="state__icon" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/></svg>
  <h3 class="state__title">No projects yet</h3>
  <p class="state__desc">Create your first project to get started.</p>
  <button class="btn btn--primary">New project</button>
</div>
```

```css
.state {
  display: flex; flex-direction: column; align-items: center;
  gap: var(--space-3);
  padding: var(--space-8) var(--space-5);
  text-align: center;
  color: var(--fg-muted);
}
.state__icon  { color: var(--fg-subtle); }
.state__title { color: var(--fg); font-size: var(--text-md); font-weight: var(--weight-medium); }
.state__desc  { font-size: var(--text-sm); max-width: 28rem; }
```

---

## Container & grid helpers

```css
.container       { width: 100%; max-width: var(--container-app); margin-inline: auto; padding-inline: var(--space-5); }
.container--prose{ max-width: var(--container-prose); }
.container--mkt  { max-width: var(--container-marketing); }

.stack > * + *   { margin-top: var(--space-4); }
.cluster         { display: flex; flex-wrap: wrap; gap: var(--space-3); align-items: center; }
.grid-2          { display: grid; gap: var(--space-5); grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); }
```
