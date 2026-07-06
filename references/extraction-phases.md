# Extraction phases — fetch, content, photos, menu, reviews, logo

Part of `rest-website-extract`. Read this file when RUNNING the extraction (Phases 1–5.8)
and for the Phase 6 validation + completeness gate. Design-signal capture (Phase 5.5 + the
design-DNA checklist) lives in `design-signals.md`.

## Phase 1 — Fetch the source HTML + start network interception

**Step A — curl (static HTML)**

If `clients/CLIENT_SLUG/source.html` already exists, skip the curl fetch.

Otherwise, read the existing site URL from `intake.md` and fetch it:
```bash
curl -s "https://RESTAURANT_URL" -o clients/CLIENT_SLUG/source.html
```

If the URL is unavailable or curl returns empty content, stop and tell the user:
"Could not fetch the site. Please save the HTML manually and place it at `clients/CLIENT_SLUG/source.html`, then re-run this skill."

**Step B — Playwright: enable network interception before first navigation**

Network interception must be registered before any `page.goto()` call so that all responses — including those on the homepage load — are captured. Enable it at Playwright browser startup:

```javascript
const interceptedResponses = [];

page.on('response', async (response) => {
  const url = response.url();
  const contentType = response.headers()['content-type'] || '';
  // Capture JSON APIs (dynamic menus, product lists)
  if (contentType.includes('application/json')) {
    try { interceptedResponses.push({ url, type: 'json', body: await response.json() }); } catch (_) {}
  }
  // Capture image requests (CDN pattern analysis)
  if (contentType.startsWith('image/')) {
    interceptedResponses.push({ url, type: 'image', contentType });
  }
});
```

`interceptedResponses` is passed to `extractFromNetwork()` in Phase 5.5 after all pages have been visited.

---

## Phase 2 — Extract structured content

Read `clients/CLIENT_SLUG/source.html` and extract:

- **Restaurant name** — from `<title>`, `<h1>`, or OG `og:site_name`
- **Tagline** — from `<h2>` near the hero, meta description, or OG `og:description`
- **About text** — from sections with class names containing "about", "story", "über", "geschichte"
- **Address** — from structured data (`schema.org/Restaurant`), footer, or contact section
- **Phone** — from `tel:` links or contact section
- **Email** — from `mailto:` links
- **Opening hours** — from structured data, or table/list patterns with day + time
- **Social links** — from footer icon links (Instagram, Facebook, TripAdvisor)
- **Reservation URL** — from prominent CTA buttons ("Reservieren", "Reserve", "Book a table")
- **Brand colors** — check in this order:
  1. CSS custom properties (`--primary-color`, `--brand-color`, `--color-accent`, `--color-gold`)
  2. `<meta name="theme-color">`
  3. Inline styles on `<header>` or `.navbar`
  4. The most frequently used non-white, non-black hex value in inline `style=` attributes

Write all extracted values into `clients/CLIENT_SLUG/content.json`, merging with existing data (do not overwrite fields that are already filled).

---

## Phase 3 — Photo extraction (run all 4 passes in order)

### Pass 1 — Standard img tags
Scan for:
- `<img src="...">` and `<img srcset="...">`
- CSS `background-image: url(...)` in `<style>` blocks and inline styles
- `<picture><source srcset="...">` elements

Collect all unique image URLs. Classify each as:
- **hero** — large, above-fold, full-width images
- **interior** — room/atmosphere shots
- **dish** — food/drink photos (look for class names: "dish", "menu", "food", "gericht", "speise")
- **logo** — site logo
- **unknown** — everything else

### Pass 2 — OG meta images
```html
<meta property="og:image" content="...">
```
These are often the best hero/brand image even when the gallery is JS-rendered. Always collect them.

### Pass 3 — 3D/WebGL gallery detection

Before attempting any further image extraction, scan for these signals:

**Stop immediately if ANY of these are found:**
- `<model-viewer>` custom element
- Script src containing: `spline-viewer`, `three.js`, `@google/model-viewer`, `holofood`, `sketchfab`, `vectary`, `8thwall`
- `<canvas>` element alongside inline scripts referencing `gl.`, `WebGLRenderingContext`, or `getContext('webgl')`

**If 3D/WebGL is detected, print this exact message and pause:**

```
PHOTO EXTRACTION BLOCKED — 3D/WebGL gallery detected.

This site uses [detected platform] to render dish photos as interactive 3D models.
Standard image scraping will not work and will return nothing.

ACTION REQUIRED — choose one:

Option A (fastest): Request high-res JPG or WebP photos directly from the
restaurant owner. Save them to:
  clients/CLIENT_SLUG/dish-photos/dish-000.jpg
  clients/CLIENT_SLUG/dish-photos/dish-001.jpg
  (continue numbering per dish)

Option B (technical): Check if the platform has a public API that serves
flat preview images. For Holofood specifically:
  1. Find the menu ID in the page source (look for holofood.de/menu/MENU_ID)
  2. Fetch: https://holofood.de/api/menu/MENU_ID/dishes
  3. Each dish object has a thumbnail_url field with a real JPG

Once photos are in clients/CLIENT_SLUG/dish-photos/, re-run:
  /rest-website-extract CLIENT_SLUG
```

Do NOT attempt to screenshot, render, or use a headless browser. It will fail or return blank images.

### Pass 4 — Hidden JSON API endpoints

Scan `<script>` blocks for XHR/fetch calls to known food platform APIs:
- `holofood.de/api/`
- `api.dish.co/` or `cdn.website.dish.co/media/` — **Note:** dish.co CDN images are real JPGs, directly downloadable with curl
- `orda.de/api/`
- `api.thefork.com/`

If a JSON endpoint is found, fetch it and extract image URLs from the response.

---

## Phase 4 — Download photos

For each collected image URL (from passes 1, 2, and 4):

```bash
curl -s "IMAGE_URL" -o "clients/CLIENT_SLUG/dish-photos/dish-NNN.jpg"
```

Number sequentially: `dish-000.jpg`, `dish-001.jpg`, etc.

Skip images smaller than 20KB — likely icons or placeholder images.

Update `content.json → media` with the local paths.

---

## Phase 5 — Extract menu sections

Parse the HTML for menu sections. Look for:
- Repeated structures with price patterns (`€`, `,-`, `.00`)
- Section headings: "Vorspeisen", "Hauptgänge", "Desserts", "Getränke", "Starters", "Mains"
- `<table>` elements with two columns (dish name + price)

For each menu item, extract:
- `name`
- `description` (if present)
- `price` (as string, e.g. "14,50 €")
- `section` (which menu category it belongs to)

If a PDF menu URL is found, note it in content.json as `"menu_pdf_url"` and flag:
"PDF menu found at [URL]. Manual extraction required — open the PDF and copy the menu items into content.json."

---

## Phase 5.6 — Menu category photos + per-dish legend symbols

**Category photos.** The source usually shows one **photo per menu category** (Drei Chinesen had a portrait photo for Kleine Gerichte, Suppen/Dim Sum, Biang Biang, Nudelsuppen, … and drink categories). On the menu page, collect every `<img>`/background image inside each category block and **map it to the category** — the `alt`/`title` often names the category ("Kleine Gerichte", "Desserts"). Download each and record `menu.<section>.photo` (or a `menu_category_photos` map keyed by a filename fragment, e.g. `biangbiang`, `soups-portrait`, `drinks-wine`). The build places these beside each category (side-portrait layout, not a cropped banner).

**Per-dish legend symbols (spice / vegetarian / vegan).** Many menus tag each dish with small coloured icons and a legend (e.g. *scharf · sehr scharf · vegetarisch · vegan*). Capture the legend labels AND each dish's symbols:
1. Try the DOM first — small `<img>`/`<svg>`/icon-font spans next to each dish; classify by colour (red/orange = spice, green = veg) and fill vs ring (ring = mild/vegetarisch, filled = strong/vegan).
2. **If the symbols are icon-font glyphs the DOM hides** (they were on Drei Chinesen — no imgs, no pseudo-content found), fall back to **vision**: screenshot each category at high DPI (dismiss the cookie banner first) and **read the coloured dots per dish by eye**, matching the legend. This is reliable where scraping fails.
3. Store per dish, e.g. `item.tags: ["scharf","vegan"]`. If per-dish capture is impossible, derive conservatively from the description ("Chili/scharf" → spicy; "Tofu/Gemüse" + no meat → vegetarian/vegan) and mark it as inferred — **never over-claim vegan** when egg/dairy/meat is present.

The build renders these as symbols on each dish + an **interactive filter** (Alle / Vegetarisch / Vegan / Scharf / Sehr scharf), on **food menus only** (never the drinks page).

---

## Phase 5.7 — Reviews / testimonials (real data only)

Restaurants surface social proof; reproduce it truthfully. **Never fabricate reviews or relabel the source** (we shipped invented "TripAdvisor" reviews on Drei Chinesen — the real ones were Google, extractable).

- Find the reviews section (heading like "Unsere Gäste über uns", "Bewertungen", "Reviews/Testimonials").
- Reviews are often a **third-party widget** — TrustIndex, Elfsight, Google Reviews, an `<iframe>`, or a slider that lazy-loads. Scroll it into view, wait, then read the rendered text. If empty in the live DOM, dump the section's `innerHTML` and parse it (TrustIndex injects a `trustindex-google-widget` template with the reviews inline).
- Capture per review: **author name, full text, star rating, and source** (Google/TripAdvisor/Facebook). Capture the **aggregate**: average + count + platform (e.g. "Google · 4,6 von 5 · 365 Bewertungen").
- Store in `content.json → reviews` (array) + `reviews_aggregate`. The build shows the source's logo/mark, the rating, and the aggregate badge.

---

## Phase 5.8 — Logo & display font (+ text effects)

The brand name in its **logo font** is a signature element — reproduce it, don't substitute a generic font.

- Determine if the header logo is an **image** (download it) or **styled text**. Inspect the computed `font-family` of the brand name / big display headings (Drei Chinesen's "Drei Chinesen" used `BlowBrush`, a self-hosted brush font, NOT the header's plain sans).
- If it's a web/self-hosted font, find the font file (look at network requests for `.woff2`/`.ttf`, or `@font-face` `src`) and **self-host the same file**; record `design.logo_font` + the file path.
- Capture its **text effects**: `text-shadow`, `-webkit-text-stroke`, gradient fills, letter-spacing. Drei Chinesen's logo was white BlowBrush with `text-shadow: 2px 2px 0 #ef4f00` (a hard brand-orange offset) — missing that effect was noticeably "off". Record `design.logo_text_effects`.
- The build applies the logo font + effects to the header logo and prominent brand-name instances (with a mobile size cap).

---

## Phase 6 — Validation and summary

Print a clear summary:

```
EXTRACTION COMPLETE — clients/CLIENT_SLUG/

Content:
  ✓ Restaurant name
  ✓ Address, phone, email
  ✓ Opening hours (N entries)
  ✓ Brand colors (primary: #XXXXXX, accent: #XXXXXX)
  ✗ Tagline — NOT FOUND (add manually to content.json)

Menu:
  ✓ N sections, N items total
  ✓ N category photos · per-dish legend symbols captured (Y/N)

Reviews:
  ✓ N reviews (source: Google) + aggregate 4,6/5 · 365

Brand:
  ✓ Logo font (BlowBrush) + text effects · favicon · patterns

Photos:
  ✓ N dish photos · hero · CTA · gallery · Instagram grid (N) · interior

TODO fields remaining: [list any fields still containing "TODO"]
```

### Completeness gate (Phase 0 inventory)

Read `content-inventory.json` and print any element marked `absent` or `TBD`:
```
COMPLETENESS — elements on the source not yet captured/placed:
  ✗ Instagram grid section — absent
  ✗ Per-dish legend symbols — absent
Re-extract these before proceeding (high-fidelity demo requires every element).
```
Do not declare extraction complete while any inventory element is `absent`. `TBD — confirm`
placements are allowed through but must be surfaced to the user.

Then print:
```
Next: /rest-website-setup CLIENT_SLUG
```

(Only if no required field is still TODO — restaurant.name, brand.primary_color, contact.address, contact.phone, reservation.url — AND the completeness gate shows no `absent` elements. Otherwise tell the user what to fill/re-extract before continuing.)

---

