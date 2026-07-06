---
name: rest-website-extract
description: Extract all content and photos from an existing restaurant website. Use when the user invokes /rest-website-extract or needs to populate content.json from a live restaurant site. Handles HTML scraping, brand color extraction, menu parsing, photo downloading, and 3D/WebGL gallery detection.
---

Extract all content and photos from an existing restaurant site. Output: a complete `content.json` and downloaded photos in `clients/CLIENT_SLUG/dish-photos/`.

---

## Pre-flight

Argument: `CLIENT_SLUG`

Check:
- `clients/CLIENT_SLUG/content.json` exists (created by `/rest-website-intake`) — if missing, stop and say: "Run `/rest-website-intake CLIENT_SLUG` first."
- `clients/CLIENT_SLUG/intake.md` exists — read it for the existing site URL

---

## Phase 0 — Prime directive: extract EVERY element (high-fidelity demo)

**The demo must contain every content, design, and marketing element the source has — nothing dropped.** A prospect viewing their demo should never think *"wait, where's my X?"* or *"why is my Y missing?"*. We reproduce **all** of their assets, placed in the corresponding spot, but in the upgraded design. (Animation/motion is a *design* decision — make it via the `frontend-design` skill. Content and assets are non-negotiable and must all be present.)

Real misses from the Drei Chinesen build that this phase exists to prevent — each had to be added by hand after the fact:
- the per-category **intro photos** on the menu pages,
- the **spice/vegetarian/vegan legend + the per-dish symbols**,
- the **logo/display font** (and its brand-colour drop-shadow),
- the **"… auf Instagram"** photo-grid section,
- the **real Google reviews** (we had fabricated them with the wrong source).

**Build a Content Inventory.** As you crawl, write `clients/CLIENT_SLUG/content-inventory.json` — one entry per distinct content/marketing element on the source, each with `{type, source_ref, asset(s), target_placement, status}`. This is the checklist the build (`/rest-website-content`) must satisfy and the completeness gate (Phase 6) verifies. At minimum, hunt for and inventory **every** item in this list — mark `present` or `absent`, never skip silently:

- [ ] Every **page** (nav AND footer links — incl. Impressum/Datenschutz/AGB) and every in-page **section** in order
- [ ] Verbatim **copy** for each section: headline, sub-copy, body, CTA labels — **exact text, never paraphrased** (store the literal strings)
- [ ] **Hero** image/video + headline + sub-line (exact)
- [ ] Every **photo gallery** ("Impressionen") and its images
- [ ] **Social embed sections** — e.g. an Instagram feed/grid ("… auf Instagram") and its thumbnails
- [ ] **Reviews / testimonials** — real text, author names, source (Google/TripAdvisor/…), and the **aggregate rating** (stars + count). Extract from review **widgets** (TrustIndex/Elfsight/Google) — see Phase 5.7. **Never fabricate or relabel.**
- [ ] **Menu**: every section, every dish (name + native-script name + description + price), **per-category photos**, and **per-dish legend symbols** (spice level, vegetarian, vegan) — see Phase 5.6
- [ ] **Logo**: is it an image or styled text? The **display/logo font** + its **text effects** (e.g. drop-shadow) — see Phase 5.8
- [ ] **Brand**: colours + ratio, fonts, favicon, decorative patterns (Phase 9)
- [ ] **Reservation** widget/link, **map** embed, **opening hours**, full **contact** block, social links
- [ ] Any **awards/badges**, delivery-service links, certifications, press mentions, banners/notices

If something exists on the source but has no obvious home in the upgraded layout, still extract it and note `target_placement: "TBD — confirm"` — do not drop it.

---

## The phases — where to read what

The full mechanics live in two reference files; load the one you need rather than everything:

| Phase | What | Read |
|---|---|---|
| 1 | Fetch source HTML + network interception | `references/extraction-phases.md` |
| 2 | Extract structured content (contact, hours, reservation) | `references/extraction-phases.md` |
| 3–4 | Photo extraction (all 4 passes) + download | `references/extraction-phases.md` |
| 5 / 5.6 / 5.7 / 5.8 | Menu sections · category photos + legend symbols · reviews (real only) · logo + display font | `references/extraction-phases.md` |
| 5.5 | **Design-signal pipeline** (theme, colours, fonts, patterns, layout) — the big one | `references/design-signals.md` |
| 6 | Validation + the **completeness gate** against the Content Inventory | `references/extraction-phases.md` |
| 9 | Design-DNA checklist + robustness gotchas (Divi, prices, bilingual names, DISH widget, footer/legal) | `references/design-signals.md` |

Execution order: 1 → 2 → 3 → 4 → 5 → 5.6 → 5.7 → 5.8 → 5.5 → 9 → 6. (Historic numbering kept so
existing notes/observations stay valid; 6 runs last because the gate checks everything.)

Write all extracted values into `clients/CLIENT_SLUG/content.json`, merging with existing data
(do not overwrite fields that are already filled). The schema is the one intake seeds from
`rest-website-intake/templates/content-schema.json`.

---

## Final Step — Write observation

Append a timestamped entry to `~/.claude/skills/rest-website-extract/observations.md`:

```markdown
## [ISO 8601 timestamp]
[One sentence: which client/site, what extracted cleanly, any selector/platform quirk worth folding into the references.]
```

If `observations.md` does not exist, create it with this frontmatter first:

```markdown
---
last-reviewed: 1970-01-01T00:00:00Z
---
```
