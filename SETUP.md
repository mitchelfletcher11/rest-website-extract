# rest-website-extract — setup

**No credentials** — it drives Claude's browser/fetch tooling to harvest a live site.

Bundled resources (keep the folder structure):
- `references/extraction-phases.md` — the phase-by-phase extraction procedure.
- `references/design-signals.md` — the brand/design signals to capture.

**Pairs with** [`rest-website-intake`](https://github.com/mitchelfletcher11/rest-website-intake): when a
restaurant has **no** existing site to extract, that skill runs the intake interview instead. Install
both if you want the full "existing-or-not" path. Both are composed by
[`any-website-workflow`](https://github.com/mitchelfletcher11/any-website-workflow) (Phase 2).
