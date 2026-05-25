# Landing / marketing page

The proven structure: **hero → social proof → features → secondary CTA → pricing → testimonials → footer**. Don't reinvent — this order converts.

## Constraints

- Max content width: `--container-marketing` (1100px). Wider feels amateur.
- Hero headline: ≤ 9 words, single benefit-oriented sentence. No jargon.
- Sub-headline: ≤ 25 words, one sentence describing what it does + for whom.
- One primary CTA + one secondary at most. Both above the fold.
- Use real product copy in placeholders, not "Feature 1 / Lorem ipsum".

## Skeleton

```html
<header class="mkt-nav">
  <div class="container container--mkt mkt-nav__inner">
    <a href="#" class="mkt-nav__brand">
      <svg class="mkt-nav__logo" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 12l9-9 9 9-9 9z"/></svg>
      Acme
    </a>
    <nav class="mkt-nav__links">
      <a href="#features">Features</a>
      <a href="#pricing">Pricing</a>
      <a href="#docs">Docs</a>
    </nav>
    <div class="mkt-nav__cta">
      <a href="#" class="btn btn--ghost btn--sm">Sign in</a>
      <a href="#" class="btn btn--primary btn--sm">Start free</a>
    </div>
  </div>
</header>

<section class="hero">
  <div class="container container--mkt hero__inner">
    <span class="eyebrow">New · Real-time collaboration</span>
    <h1 class="hero__title">Ship product specs your team actually reads.</h1>
    <p class="hero__sub">A spec editor built for product teams who hate Google Docs. Collaborate in real time, link decisions to tickets, and never lose context again.</p>
    <div class="hero__cta">
      <a href="#" class="btn btn--primary btn--lg">Start free — no card</a>
      <a href="#" class="btn btn--secondary btn--lg">Watch demo (2 min)</a>
    </div>
    <p class="hero__note">Free for teams up to 5. No credit card.</p>
  </div>
</section>

<section class="logos">
  <div class="container container--mkt">
    <p class="logos__label">Trusted by product teams at</p>
    <div class="logos__row">
      <span>Notion</span><span>Linear</span><span>Vercel</span><span>Figma</span><span>Stripe</span>
    </div>
  </div>
</section>

<section id="features" class="features">
  <div class="container container--mkt">
    <header class="section-header">
      <span class="eyebrow">Features</span>
      <h2>Everything you wish your spec tool did.</h2>
    </header>
    <div class="features__grid">
      <article class="feature">
        <div class="feature__icon"><!-- svg --></div>
        <h3>Real-time co-editing</h3>
        <p>See cursors, comments and edits as they happen. No conflicts, no merge headaches.</p>
      </article>
      <!-- 5 more features -->
    </div>
  </div>
</section>
```

## CSS

```css
.mkt-nav {
  position: sticky; top: 0; z-index: var(--z-sticky);
  background: color-mix(in oklch, var(--bg) 80%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}
.mkt-nav__inner { display: flex; align-items: center; justify-content: space-between; height: 4rem; }
.mkt-nav__brand { display: flex; align-items: center; gap: var(--space-2); font-weight: var(--weight-semibold); text-decoration: none; color: var(--fg); }
.mkt-nav__logo  { width: 1.25rem; height: 1.25rem; color: var(--brand); }
.mkt-nav__links { display: flex; gap: var(--space-5); }
.mkt-nav__links a { color: var(--fg-muted); font-size: var(--text-sm); font-weight: var(--weight-medium); text-decoration: none; }
.mkt-nav__links a:hover { color: var(--fg); }
.mkt-nav__cta   { display: flex; gap: var(--space-2); }

.eyebrow {
  display: inline-block;
  padding: var(--space-1) var(--space-3);
  background: var(--brand-subtle);
  color: var(--brand);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
}

.hero { padding: var(--space-9) 0; }
.hero__inner { display: flex; flex-direction: column; align-items: center; text-align: center; gap: var(--space-5); }
.hero__title {
  font-size: clamp(2.25rem, 5vw, 3.75rem);
  line-height: 1.05;
  letter-spacing: var(--tracking-tight);
  max-width: 16ch;
  font-weight: var(--weight-bold);
  /* Optional subtle gradient on accent text */
  background: linear-gradient(180deg, var(--fg) 0%, color-mix(in oklch, var(--fg) 70%, var(--brand)) 100%);
  -webkit-background-clip: text; background-clip: text; color: transparent;
}
.hero__sub   { font-size: var(--text-md); color: var(--fg-muted); max-width: 56ch; line-height: var(--leading-relaxed); }
.hero__cta   { display: flex; gap: var(--space-3); flex-wrap: wrap; justify-content: center; }
.hero__note  { font-size: var(--text-xs); color: var(--fg-subtle); }

.logos { padding: var(--space-6) 0; border-block: 1px solid var(--border); }
.logos__label { text-align: center; color: var(--fg-subtle); font-size: var(--text-sm); margin-bottom: var(--space-4); }
.logos__row { display: flex; justify-content: space-around; flex-wrap: wrap; gap: var(--space-6); color: var(--fg-muted); font-weight: var(--weight-semibold); opacity: 0.75; }

.section-header { text-align: center; margin-bottom: var(--space-7); display: flex; flex-direction: column; align-items: center; gap: var(--space-3); }
.section-header h2 { font-size: clamp(1.875rem, 3vw, 2.25rem); max-width: 24ch; }

.features { padding: var(--space-9) 0; }
.features__grid {
  display: grid;
  gap: var(--space-5);
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}
.feature {
  padding: var(--space-5);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  background: var(--bg-elevated);
}
.feature__icon {
  width: 2.5rem; height: 2.5rem;
  border-radius: var(--radius-md);
  background: var(--brand-subtle);
  color: var(--brand);
  display: grid; place-items: center;
  margin-bottom: var(--space-4);
}
.feature h3 { font-size: var(--text-md); margin-bottom: var(--space-2); }
.feature p  { color: var(--fg-muted); font-size: var(--text-sm); line-height: var(--leading-relaxed); }
```

## Do / don't

- **Do**: use `clamp()` for hero font sizes so they're responsive without media queries.
- **Do**: cap copy width with `ch` units (`max-width: 56ch`) for readable line lengths.
- **Do**: keep the nav sticky with a translucent backdrop-blur. Looks modern, doesn't fight content.
- **Don't**: use stock-photo-style gradient backgrounds. Subtle gradient on hero text is fine; loud purple backgrounds are not.
- **Don't**: put a video autoplay in the hero. It tanks LCP.
- **Don't**: use more than 2 font weights in a section.
