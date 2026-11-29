# Portfolio research pass — case-study depth + one-click + permalink

**Date:** 2026-11-29
**Status:** Approved to proceed
**Builds on:** 2026-11-28-visual-refresh-design.md, 2026-11-29-signal-trace-design.md

## Intent
Research across popular portfolio types (developer, product/UX, creative-tech, motion/3D, brutalist, minimal, editorial, bento, gallery, photographer, writer, studio, agency, terminal, freelancer) shows this portfolio is already strong on restraint, one signature, honest status, a11y, and one-click case studies. The marginal gap is **case-study completeness** (NN/g + Figma + MarkedUp + NerdzillaTech): role and constraints are not surfaced, and evidence isn't explicitly split. Add permalink + true one-click. No copy rewrite, no structure change, nothing invented.

## Goals
1. Render existing `role` in the case modal. (S1)
2. Add optional `constraints[]`; render only if non-empty; populate with facts already in data. (S2)
3. Keep outcomes vs limitations separate; no rewording. (S3)
4. `#case/<id>` permalink + load-from-hash + restore. (S4)
5. One click: active-row re-click + inspector `Read case study` + permalink; no nested button. (S5)

## Non-goals / preserved
Index/Dossier, sections, existing copy, grid, header masthead→pill, no framework, file:// + Pages, self-hosted fonts, WCAG AA, light/dark, print, no-JS, reduced-motion, CLS 0. No new sections. No invented metrics. No dark-first/WebGL/scroll-jacking.

## Constraints sourced from existing data (nothing invented)
- FundusNet: research prototype not clinically validated; public dataset; generalization untested; ongoing.
- JobMatch AI: ongoing prototype; doesn't predict hiring/verify employer; extraction can miss context; untrusted input.
- FinAI: completed prototype; insight depends on Gemini + logged transactions; no formal accuracy evaluation.
- LedgePill: ongoing beta; Linux primary; Windows/Android less tested; no shared web runtime.

## Approaches considered
1. Case-study depth only. 2. Depth + one-click + permalink (chosen). 3. Research-only. (As presented; user chose "everything" = Approach 2 + all items.)

## Nested-button note
`.project-row` is `<button>`; per-row case-study `<button>` can't nest. S5 satisfied by active-row re-click + inspector + permalink, not a second nested button. Not silently dropped.

## Verification
axe 0 light/dark/mobile + modal; CLS 0 320–1440; validator 0; print; no-JS; reduced-motion; keyboard/focus restoration; file://; `impeccable detect --json --changed`.

## What's left to the builder
Order rendered blocks; reuse `openDialog/closeDialog` focus; `history.replaceState`; `readCaseHash`; CSS `.case-constraints` reusing `.case-list`.
