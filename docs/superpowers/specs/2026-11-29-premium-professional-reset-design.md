# Premium professional reset — brutalist accents + guarded morphism

**Date:** 2026-11-29
**Status:** Approved
**Builds on:** 2026-11-28-visual-refresh, 2026-11-29-signal-trace, 2026-11-29-portfolio-research-pass

## Intent
Clean ≠ premium. Reset type scale, spacing, hierarchy, and duplication. Premium professionalism is baseline. **Brutalist accents only where they improve structure** (hairlines, type-led headers, square data, honest labels). **Morphism (glass) only where it improves depth** (header pill, sticky inspector, dialog, drawer), fully guarded.

**Cannot see images;** grounded in research + DOM audit. Structural verification, not visual pixel review.

## Non-goals / preserved
Index/Dossier, sections, copy, no framework, file://+Pages, self-hosted fonts, no-JS, print, reduced-motion, CLS 0, WCAG AA, light/dark parity, header masthead→pill, no invented metrics. No new sections. No WebGL. No scroll-jacking. No dark-first-only. No chaotic brutalism. No glass under body text.

## Baseline (dominant)
Type rem: body 1rem/1.6; h1 clamp→2.2; h2→1.6; h3 1.25; meta 0.8125; labels 0.6875→0.75; **no <11px.** 8-pt spacing; section 96/64; pad 24/32. Neutral + one accent; AA. Single display moment; no equal-weight. Case study readable; role once; status once; constraints≠limitations. Shorter hero.

## Brutalist accents (only where required)
1px hairlines section+table; type-led headers + mono `01–05`; square data edges; keep control radius; literal labels. Not whole-site brutalism.

## Morphism (only if useful, guarded)
Glass header pill; sticky inspector; dialog; drawer. `@supports backdrop-filter`; solid fallback; `prefers-reduced-transparency`; AA on fallback; `color-scheme`; print solid; no-JS unaffected; reduced-motion unaffected. Not under body text. Not everywhere.

## Concrete fixes from DOM audit
- `#modal-category` duplication → render **role once + status once, labelled**.
- `constraints` vs `limitations` duplication → separate, no shared string.
- 20 nodes <11px → ≥11px.
- Oversized hero → shorter + smaller.

## Verification
axe 0; AA incl glass+fallback; CLS 0 320–1440; validator 0; print solid; no-JS; reduced-motion; keyboard; `file://`; no <11px; no duplication; `node --check`; `impeccable` no errors.

## What's left to builder
Targeted edits in `css/styles.css`, `js/main.js` (`#modal-category`), `js/data.js` (dedupe `constraints`); no new files beyond this doc.
