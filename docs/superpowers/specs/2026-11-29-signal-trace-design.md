# Signal Trace — Distinctive Identity Pass

**Date:** 2026-11-29
**Status:** Implemented
**Scope:** Visual identity and component language. Content, sections, and copy stay.

## Intent

The Cool Studio refresh is clean and readable, but its identity is carried by palette and type rather than by a system. A visitor remembers "a cool-toned report," not a specific idea.

Online review of 2026 developer portfolios changes the obvious move. Near-black is the default: 53.1% of 32 sampled developer portfolios use a near-black background, and the recent Awwwards developer/portfolio winners are almost entirely dark, motion-led sites. Light portfolios are rare (3.1% of the same sample). Maria's site already owns two rare things: a light, cool palette and a live architecture map. The next pass should make the map's language the site's identity instead of a hero-only widget.

Success: a visitor describes the page as "the portfolio with the signal map," and a recruiter can still scan work, proof, and contact in one pass.

## Goals

1. Make cobalt the functional signal color: primary actions, active navigation, selected rows, focus, and map routes.
2. Carry one motif — route + node — through section rules, the project index, the inspector, and the footer.
3. Remove duplicate status chrome. One status indicator per context, not a legend plus a badge plus row text.
4. Make the capabilities matrix the visual lead of its section instead of a panel below two paragraphs.
5. Tighten mobile filters and contact form spacing.

## Non-goals

- No content rewrite, new sections, or new claims.
- No framework, build step, or runtime dependency. Stays static HTML, CSS, and vanilla JS.
- No font change. Geist and Geist Mono stay.
- No dark-first redesign. Light remains the primary identity; dark is parity.
- No new WebGL scene or 3D engine. The existing canvas stays.
- No OG card regeneration. That remains a separate follow-up.

## Anti-goals

- Cobalt decoration on every element.
- Glow gradients or a dark "award site" clone.
- More uppercase labels or mono metadata.
- Identical rounded cards for every block.
- A motif so repeated it becomes wallpaper.

## Constraints

- Works over `file://` and GitHub Pages.
- WCAG AA in light and dark.
- CLS 0 from 320 to 1440 px.
- Print, no-JS, reduced-motion, and keyboard states preserved.
- No horizontal overflow at 320–1440 px.
- Header masthead-to-pill behavior unchanged.

## Research summary

- **Create Today, 32 web developer portfolios (updated Aug 2026):** background luminance is 53.1% near-black, 28.1% white/near-white, 15.6% dark, 3.1% light. Color intensity is 53.1% monochrome, 40.6% muted, 6.3% vivid. Hero imagery is 41.9% photography, 19.4% product screenshot, 19.4% illustration, 16.1% none, 3.2% 3D artwork.
- **Awwwards developer and portfolio winners (Nov 2026):** dark, motion-led, one strong idea per site. Light sites are the exception, not the norm.
- **Colorlib developer portfolio survey (Sep 2026):** work before biography, one-page structure, sticky navigation, live and source links, a résumé, and one-step contact are the repeated strengths.

Conclusion: going dark would make the site match the default. The differentiators are the light cool base and the live map. Build the identity around those.

## Approaches considered

### 1. Signal trace — chosen

Use the hero map's language as the site system. Cobalt routes, node dots, and terminal marks become the section rules, the selected-row marker, the inspector's flow connector, and the footer close. Primary actions become cobalt. Duplicate status chrome goes away.

**Trade-off:** mostly CSS and small HTML/JS edits, so the layout stays familiar. Distinctiveness comes from coherence, not a new structure.

### 2. Evidence ledger

Push the audit metaphor: large folio numerals, alternating row bands, stamped statuses, a tabular project index.

**Trade-off:** strong editorial character, but it leans further into "report," which is already the current direction, and can feel cold.

### 3. Diagnostic instrument

Deep navy panels, luminous traces, map-led section transitions, project readouts.

**Trade-off:** most memorable, but it copies the dark award-winner default, risks light-mode clarity, and adds the most implementation and accessibility risk.

**Why signal trace:** it is specific to Maria's work (systems, evidence, connections), uses the strongest existing asset, keeps the rare light palette, and improves scanability instead of trading it away.

## Design

### Color roles

| Role | Light | Dark |
|---|---|---|
| Signal / primary action | `#1F4FD8` | `#7AA2FF` |
| Signal hover | `#173FB0` | `#9DBBFF` |
| Selected surface | `#DEE4F5` | `#16233F` |
| Text on signal | `#FFFFFF` | `#0A0E15` |

- Primary button: signal background, text-on-signal. Light contrast 6.63:1; dark 7.77:1.
- Cobalt text on paper is 6.07:1; on white 6.63:1.
- Status colors stay semantic and appear only as a 6 px dot beside a sentence-case label.
- Cobalt is not used for body copy, borders at rest, or decorative fills.

### Type

Unchanged: Geist for display, body, and interface; Geist Mono for section indices, numerals, code, and the command line. Labels stay sentence case. No new uppercase.

### The trace motif

Four placements only:

1. **Section header.** The existing 1 px top rule stays neutral. A 2 px × 28 px cobalt segment sits at the left edge, ending in a 6 px node dot. The section index sits below it.
2. **Selected project row.** A 2 px cobalt inset bar on the left, a cobalt title, and the existing tinted surface. No extra node; the bar is the signal.
3. **Inspector flow.** The numbered system-flow list gets a 1 px vertical connector with a 4 px node at each step. The top rule becomes a short cobalt line ending in a node.
4. **Footer.** The top border ends in a terminal node at the right edge, closing the index.

Everything else stays quiet. No trace on cards, chips, or form fields.

### Components

**Buttons**
- Primary: cobalt fill, white text, 8 px radius. Hover deepens to `#173FB0`.
- Secondary: transparent with `--border-control`; hover surface.
- Ghost: cobalt underline on hover, not at rest.
- Focus: 2 px cobalt ring with a 2 px offset; on cobalt buttons, a white inner ring so the edge stays visible.

**Filters**
- Sentence case, 0.7 rem, 8 px radius.
- Active: cobalt fill, white text.
- Mobile: single-row horizontal scroll with a subtle fade at the right edge; no three-row wrap.

**Status**
- Dot + label only. 0.7 rem, sentence case, `--text-2`.
- Remove the status legend row from the projects toolbar. The labels in each row and in the inspector carry the meaning.

**Project index**
- Active row: `--accent-soft`, 2 px cobalt inset bar, cobalt title, cobalt index numeral.
- Hover: surface, no cobalt.
- Mobile padding tightens from `26px 62px 26px 16px` to `20px 44px 20px 14px`.

**Inspector**
- White surface, 10 px radius, existing shadow.
- Top rule becomes a 38 px cobalt line with a 6 px node at its right end.
- Flow list gets the vertical connector described above.
- Impact block gets a 2 px cobalt left border on `--accent-soft`.

**Capabilities**
- Reorder the section: evidence matrix first, bio second. The matrix is the proof; the bio explains it.
- Matrix becomes the wider left column (`1.35fr`), bio the narrower right (`0.65fr`).
- Matrix heading drops to `clamp(1.2rem, 1.6vw, 1.45rem)` and sits on one line with the reset control.
- Bio keeps its heading and paragraphs; CLI shortcuts move to the bottom of the bio column.
- On mobile, matrix first, bio second; CLI shortcuts stay visible.

**Contact**
- Form gap 12 px; field bottom margin 12 px; textarea min-height 112 px.
- Primary button cobalt.
- Email underline cobalt; social pills hover cobalt.
- No new fields or copy.

**Footer**
- Wordmark moves from `--text-3` to `--text-2` for presence.
- Final trace node at the right edge of the top border.
- Link hover stays cobalt.

### Motion

- Section trace draws in once with `transform: scaleX(0)` to `scaleX(1)` over 500 ms when the section becomes visible. If the existing reveal observer does not expose a section-level class, use a CSS-only entrance on load for the hero and leave the rest static.
- Row hover: the cobalt bar stays 2 px; no layout shift.
- Canvas: existing idle drift and pointer parallax stay. Routes and nodes use the new signal color.
- `prefers-reduced-motion: reduce` removes the draw and all transforms.

### Accessibility

- Every status keeps a text label; removing the legend removes no information.
- Cobalt is never the only carrier of state: active rows also use tint and title color; focus uses a ring; status uses a label.
- Contrast targets: primary button 6.63:1 light, 7.77:1 dark; cobalt text 6.07:1 on paper.
- The reordered capabilities section keeps a logical heading order: section `h2`, matrix `h3`, bio `h3`.
- The matrix remains keyboard-operable; reordering does not change tab order within it.
- Print drops the trace marks and keeps the cobalt accent as a dark blue.

## Implementation notes

- Add tokens: `--trace`, `--trace-hover`, `--on-signal`, `--node`. Map them to the existing accent values; do not introduce a second blue.
- Section trace uses `.section-header::before` and `::after` with `position: absolute`; no HTML change.
- Active row uses `box-shadow: inset 2px 0 0 var(--trace)`; no layout shift.
- Inspector flow connector uses `border-left` on the list plus `::before` nodes on each `li`; the existing step numbers stay.
- Footer node uses `.site-footer::after`.
- Remove the `#project-status-legend` block from `index.html` and the `renderStatusLegend()` call from `js/main.js`. Keep `createStatusBadge` for rows and the inspector.
- Reorder `.obs-graph` before `.obs-bio` in `index.html`; adjust `.observatory-grid` columns in CSS.
- Mobile filters: `.filter-group` becomes `overflow-x: auto` with `flex-wrap: nowrap` under 640 px; add `scrollbar-width: none` and a right-edge mask.
- Canvas: update route and node colors to read `--trace`; keep the existing fallbacks.

## Verification

1. Screenshots at 1440, 1024, 390 in light and dark: hero, projects, capabilities, research, contact, footer.
2. axe-core WCAG 2.1 AA in light, dark, pill, mobile, drawer, and CLI states.
3. CLS 0 at 320, 390, 480, 600, 768, 900, 1024, 1180, 1280, 1440.
4. Contrast spot-checks for cobalt button, cobalt text, status labels, and focus rings.
5. Validator 0 messages; print PDF; no-JS; reduced motion; overflow check.
6. Confirm header masthead-to-pill behavior is unchanged.

## Decisions resolved at approval

- Primary buttons are cobalt in both themes, luminous cobalt with dark text in dark mode.
- The status legend is removed; labels remain in every row and in the inspector.
- Capabilities are matrix-first, with the bio and command shortcuts second.

## Follow-ups

- Regenerate `assets/og-card.png` in the new identity.
- Update the design-system notes in `README.md` after the build.
