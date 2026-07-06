# Design-signal extraction — the source's rendered design, not just its content

Part of `rest-website-extract`. Read this file when capturing the source's DESIGN (Phase 5.5
signal pipeline + the Phase 9 design-DNA checklist). Everything runs in a rendered browser
(Playwright) — colours, margins, patterns only exist after CSS applies.

## Contents
- Phase 5.5 — Design signal extraction (all tools, all pages)
  - Pipeline architecture
  - Tool 1 — Static HTML extractor
  - Tool 2 — Playwright extractor (all pages)
  - Tool 3 — Network interceptor
  - Adding future tools
  - Global signals — run on EVERY page
  - Home page signals
  - About page signals
  - Menu page signals
  - Contact page signals
  - Aggregation
- Phase 9 — Capture the source's DESIGN DNA

## Phase 5.5 — Design signal extraction (all tools, all pages)

This phase runs a **multi-tool signal pipeline**. Every tool used in this skill contributes design signals to a shared accumulator. Signals are merged at the end using a confidence-priority system. When a future tool is added to the workflow, it registers one extractor function and automatically participates in the merge — no other code changes needed.

### Pipeline architecture

```javascript
class DesignSignalAccumulator {
  constructor() { this.layers = []; }

  // Each tool calls this with its name, signals, and per-field confidence (0–1)
  register(toolName, signals, confidence = 0.7) {
    this.layers.push({ tool: toolName, signals, confidence });
  }

  // Merge: for each field, take the value from the highest-confidence tool that has it
  // If multiple tools agree on a value, confidence compounds (up to 1.0)
  merge() {
    const result = {};
    const scores = {};

    for (const { tool, signals, confidence } of this.layers) {
      for (const [key, value] of Object.entries(signals)) {
        if (value === null || value === undefined) continue;
        if (!result[key] || confidence > (scores[key] || 0)) {
          result[key] = value;
          scores[key] = confidence;
        }
      }
    }
    result._sources = this.layers.map(l => l.tool);
    return result;
  }
}

const signals = new DesignSignalAccumulator();

// ── REGISTER ALL TOOLS HERE ──────────────────────────────────────────────────
// To add a future tool: call signals.register(toolName, await extractXxx(...), confidence)
// before the merge() call at the bottom of this phase.
// ────────────────────────────────────────────────────────────────────────────

signals.register('static-html',    await extractFromStaticHTML(sourceHtml),           0.6);
signals.register('playwright',     await extractFromPlaywright(page, allPageUrls),     0.9);
signals.register('network-intercept', await extractFromNetwork(interceptedResponses), 0.8);
// signals.register('screenshot-ai',  await extractFromScreenshots(screenshots),      0.95);
// signals.register('css-file',        await extractFromCssFiles(downloadedCss),      0.85);

const design = signals.merge();
```

Confidence levels reflect each tool's reliability for visual signal extraction:
- **0.9 — Playwright**: computed styles after full JS execution — most reliable for visual properties
- **0.85 — CSS file parser**: exact design token values from source stylesheets
- **0.8 — Network intercept**: structural signals from API response shapes
- **0.6 — Static HTML**: class names and markup patterns — useful but may not reflect rendered state
- *Future tools set their own confidence based on what they measure*

---

### Tool 1 — Static HTML extractor

**Scope:** Structural signals readable from raw markup without a browser. Runs on the `source.html` already downloaded in Phase 1 — no additional network requests.

```javascript
async function extractFromStaticHTML(html) {
  const signals = {};

  // Section ordering from DOM structure
  const sectionMatches = html.match(/<(section|div)[^>]*(class|id)="([^"]*)"[^>]*>/gi) || [];
  const sectionClasses = sectionMatches.map(m => (m.match(/(?:class|id)="([^"]*)"/)?.[1] || '').toLowerCase());
  const menuIdx = sectionClasses.findIndex(c => /menu|speise|carte/.test(c));
  const storyIdx = sectionClasses.findIndex(c => /about|story|uber|über/.test(c));
  signals.section_emphasis = menuIdx !== -1 && menuIdx < storyIdx ? 'menu-first' : 'story-first';

  // Decorative elements detectable in raw HTML
  const decorative = [];
  if (/[一-鿿぀-ヿ가-힯]/.test(html)) decorative.push('cultural-script');
  if (/feTurbulence|feDisplacementMap/.test(html)) decorative.push('grain-texture');
  if (/class="[^"]*(?:rule|divider|separator)[^"]*"/.test(html)) decorative.push('decorative-rules');
  if (signals.decorative_elements) decorative.push(...signals.decorative_elements);
  signals.decorative_elements = [...new Set(decorative)];

  // Nav item count — rough indicator of site complexity
  const navLinks = (html.match(/<nav[^>]*>[\s\S]*?<\/nav>/i)?.[0] || '').match(/<a /gi) || [];
  signals.nav_item_count = navLinks.length;

  // Schema.org structured data — strongest content signals available
  const schemaMatch = html.match(/<script[^>]*type="application\/ld\+json"[^>]*>([\s\S]*?)<\/script>/i);
  if (schemaMatch) {
    try {
      const schema = JSON.parse(schemaMatch[1]);
      if (schema.hasMap) signals.has_map = true;
      if (schema.servesCuisine) signals.cuisine_type = schema.servesCuisine;
      if (schema.priceRange) signals.price_range = schema.priceRange; // €, €€, €€€
    } catch (_) {}
  }

  // CSS class naming convention — tells you about the codebase's design system
  const allClasses = (html.match(/class="([^"]*)"/g) || []).join(' ');
  const hasBEM = /(?:\w+)__(?:\w+)/.test(allClasses);
  const hasUtility = /(?:flex|grid|text-|bg-|p-\d|m-\d)/.test(allClasses);
  signals.css_naming = hasBEM ? 'bem' : hasUtility ? 'utility' : 'semantic';

  // Item numbers in menu markup
  signals.menu_item_numbers = /(?:^|\s)\d{2,3}[\s\.\-\)]/m.test(html);

  return signals;
}
```

---

### Tool 2 — Playwright extractor (all pages)

**Scope:** Computed CSS, rendered layout, JavaScript-driven content. Runs on every discovered URL — global signals are collected from all pages and merged by mode, page-specific signals run once on the right page type.

```javascript
// Page classification
function classifyPage(url, title) {
  const t = (url + title).toLowerCase();
  if (/menu|speise|karte|carte|card/.test(t)) return 'menu';
  if (/about|uber|über|story|storia|nosotros/.test(t)) return 'about';
  if (/contact|kontakt|reach|adress/.test(t)) return 'contact';
  if (/lunch|mittag|midi|pranzo|mittagsmenu/.test(t)) return 'lunch';
  if (/gallery|galerie|photos|fotos/.test(t)) return 'gallery';
  return 'home';
}

// Global signals — run on EVERY page, merge by mode across all pages
async function extractGlobalSignals(page) {
  return {
    nav_style: await page.evaluate(() => {
      const nav = document.querySelector('nav, header, .site-header');
      if (!nav) return 'static';
      const pos = getComputedStyle(nav).position;
      return (pos === 'fixed' || pos === 'sticky') ? 'sticky-dark' : 'static';
    }),

    color_dominance: await page.evaluate(() => {
      let boldCount = 0, subtleCount = 0;
      document.querySelectorAll('section, header, footer, .hero, [class*="section"]').forEach(el => {
        const bg = getComputedStyle(el).backgroundColor;
        if (bg && bg !== 'rgba(0, 0, 0, 0)' && el.offsetHeight > 80) boldCount++;
        else subtleCount++;
      });
      return boldCount > 3 ? 'bold' : 'subtle';
    }),

    typography_scale: await page.evaluate(() => {
      const h1 = document.querySelector('h1');
      if (!h1) return 'editorial';
      const ratio = parseFloat(getComputedStyle(h1).fontSize) /
        (parseFloat(getComputedStyle(document.body).fontSize) || 16);
      return ratio > 5 ? 'display' : ratio > 3 ? 'editorial' : 'moderate';
    }),

    decorative_elements: await page.evaluate(() => {
      const found = [];
      const headingText = [...document.querySelectorAll('h1,h2,h3')].map(h => h.textContent).join('');
      if (/[一-鿿぀-ヿ가-힯]/.test(headingText)) found.push('cultural-script');
      if (document.documentElement.innerHTML.includes('feTurbulence')) found.push('grain-texture');
      if (document.querySelector('[class*="rule"],[class*="divider"],[class*="separator"]')) found.push('decorative-rules');
      const bigChar = [...document.querySelectorAll('*')].find(el => {
        const fs = parseFloat(getComputedStyle(el).fontSize);
        return fs > 120 && parseFloat(getComputedStyle(el).opacity) < 0.2 && el.textContent.trim().length <= 2;
      });
      if (bigChar) found.push('watermark-character');
      return found;
    }),

    footer_style: await page.evaluate(() => {
      const footer = document.querySelector('footer, .site-footer');
      if (!footer) return null;
      const cols = getComputedStyle(footer).gridTemplateColumns;
      const colCount = cols ? cols.split(' ').filter(Boolean).length : 1;
      return {
        columns: colCount > 2 ? 'multi-column' : colCount === 2 ? 'two-column' : 'single',
        dark: /rgb\((0|[1-3]\d),(0|[1-3]\d),(0|[1-3]\d)\)/.test(getComputedStyle(footer).backgroundColor),
        has_social_icons: !!(footer.querySelector('[href*="instagram"],[href*="facebook"],[href*="twitter"]')),
      };
    }),
  };
}

// Home page: hero + features + CTA
async function extractHomeSignals(page) {
  const heroEl = await page.$('.hero,[class*="hero"],[class*="banner"],header section');
  if (!heroEl) return {};
  const hasBgImg = await page.evaluate(el => getComputedStyle(el).backgroundImage !== 'none', heroEl);
  const childCount = (await heroEl.$$(':scope > *')).length;
  const hero_treatment = hasBgImg ? 'full-bleed-photo' : childCount === 2 ? 'split' : 'minimal';

  const h1 = await heroEl.$('h1');
  const hero_text_style = h1 ? await page.evaluate(el => ({
    has_eyebrow: !!el.previousElementSibling && parseFloat(getComputedStyle(el.previousElementSibling).fontSize) < 14,
    text_transform: getComputedStyle(el).textTransform,
    subtitle_treatment: (() => {
      const s = el.nextElementSibling;
      return s ? (parseFloat(getComputedStyle(s).opacity) < 0.7 ? 'muted' : 'prominent') : 'none';
    })(),
  }), h1) : {};

  const cta = await heroEl.$('a[class*="btn"],a[class*="button"],a[class*="cta"]');
  const cta_button_style = cta ? await page.evaluate(el => {
    const hasBg = getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)';
    const hasBorder = getComputedStyle(el).borderWidth !== '0px';
    return hasBg && !hasBorder ? 'filled' : hasBorder && !hasBg ? 'outline' : 'filled-border';
  }, cta) : 'outline';

  const has_features_bar = !!(await page.$('[class*="features"],[class*="highlights"],[class*="icons-bar"]'));
  const section_emphasis = await page.evaluate(() => {
    const secs = [...(document.querySelector('main,body')?.children || [])];
    const mIdx = secs.findIndex(s => /menu|speise/.test(s.className + s.id));
    const aIdx = secs.findIndex(s => /about|story|uber/.test(s.className + s.id));
    return mIdx !== -1 && mIdx < aIdx ? 'menu-first' : 'story-first';
  });

  return { hero_treatment, hero_text_style, cta_button_style, has_features_bar, section_emphasis };
}

// About page: layout + text micro-aesthetic
async function extractAboutSignals(page) {
  const aboutEl = await page.$('[class*="about"],[class*="story"],[class*="uber"]');
  if (!aboutEl) return {};
  const cols = await page.evaluate(el => getComputedStyle(el).gridTemplateColumns, aboutEl);
  const about_layout = cols && cols.split(' ').length >= 2 ? 'two-column' : 'centered';
  const p = await aboutEl.$('p');
  const about_text_style = p ? await page.evaluate(el => ({
    line_height_ratio: parseFloat(getComputedStyle(el).lineHeight) / parseFloat(getComputedStyle(el).fontSize),
    has_signature: !!document.querySelector('[class*="signature"],[class*="owner"],[class*="chef"]'),
    paragraph_spacing: parseFloat(getComputedStyle(el).marginBottom),
  }), p) : {};
  return { about_layout, about_text_style };
}

// Menu / gallery / lunch pages: photo treatment + card micro-aesthetic
async function extractMenuSignals(page) {
  const sig = {};

  const gridEl = await page.$('[class*="grid"],[class*="gallery"],[class*="card-list"]');
  if (gridEl) {
    const cols = await page.evaluate(el => {
      const c = getComputedStyle(el).gridTemplateColumns;
      return c ? c.split(' ').filter(Boolean).length : 1;
    }, gridEl);
    sig.photo_treatment = cols >= 3 ? 'card-grid' : cols === 2 ? 'editorial' : 'strips';
  }

  const sH = await page.$('[class*="section"] h2,[class*="category"] h2,[class*="menu"] h2');
  if (sH) {
    sig.section_header_style = await page.evaluate(el => {
      const fs = parseFloat(getComputedStyle(el).fontSize);
      const hasEyebrow = !!el.previousElementSibling && parseFloat(getComputedStyle(el.previousElementSibling).fontSize) < 14;
      return fs > 48 ? 'display-scale' : hasEyebrow ? 'eyebrow-plus-title' : 'standard';
    }, sH);
  }

  const itemEl = await page.$('[class*="menu-item"],[class*="dish"],[class*="food-item"],[class*="product"]');
  if (itemEl) {
    const img = await itemEl.$('img');
    const nameEl = await itemEl.$('[class*="title"],[class*="name"],h3,h4');
    if (img && nameEl) {
      sig.menu_card_text_position = await page.evaluate((img, text) => {
        const ir = img.getBoundingClientRect(), tr = text.getBoundingClientRect();
        return tr.y >= ir.y && tr.y <= ir.y + ir.height ? 'overlay' : 'below';
      }, img, nameEl);
    } else {
      sig.menu_card_text_position = img ? 'overlay' : 'text-only';
    }

    const priceEl = await itemEl.$('[class*="price"],[class*="preis"],[class*="cost"]');
    if (priceEl) {
      sig.menu_price_style = await page.evaluate(el => {
        const hasBg = getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)';
        const fs = parseFloat(getComputedStyle(el).fontSize);
        const pfs = parseFloat(getComputedStyle(el.parentElement).fontSize);
        return hasBg ? 'badge' : fs >= pfs ? 'large-inline' : 'subtle-inline';
      }, priceEl);
    }

    sig.bilingual_weight = await page.evaluate(el => {
      const sizes = [...el.querySelectorAll('p,span,h3,h4,div')].map(t =>
        parseFloat(getComputedStyle(t).fontSize)).filter(Boolean);
      return sizes.length < 2 || (Math.max(...sizes) - Math.min(...sizes)) < 4 ? 'equal' : 'primary-secondary';
    }, itemEl);
  }

  return sig;
}

// Contact page: hours layout + map + form
async function extractContactSignals(page) {
  const hoursEl = await page.$('[class*="hours"],[class*="opening"],[class*="offnungszeit"],[class*="horaire"]');
  const hours_display_style = hoursEl ? await page.evaluate(el => {
    const rows = el.querySelectorAll('tr,[class*="row"],[class*="item"]');
    return {
      layout: getComputedStyle(el).display === 'grid' ? 'two-column-grid' : rows.length ? 'row-list' : 'prose',
      uses_dividers: [...rows].some(r => getComputedStyle(r).borderBottomWidth !== '0px'),
    };
  }, hoursEl) : null;
  return {
    hours_display_style,
    has_map: !!(await page.$('iframe[src*="maps"],iframe[src*="google"],.map-container,[class*="map"]')),
    has_contact_form: !!(await page.$('form,[class*="contact-form"],[class*="wpcf7"]')),
  };
}

async function extractFromPlaywright(page, allPageUrls) {
  // 1. Global signals — sample every page, take mode
  const globalSamples = [];
  for (const url of allPageUrls) {
    await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 10000 }).catch(() => {});
    globalSamples.push(await extractGlobalSignals(page));
  }
  const merged = mergeByMode(globalSamples); // most common value per field across all pages

  // 2. Page-specific signals — run once per page type
  for (const url of allPageUrls) {
    await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 10000 }).catch(() => {});
    const type = classifyPage(url, await page.title().catch(() => ''));
    const pageSig =
      type === 'home'    ? await extractHomeSignals(page) :
      type === 'about'   ? await extractAboutSignals(page) :
      type === 'contact' ? await extractContactSignals(page) :
      (type === 'menu' || type === 'gallery' || type === 'lunch') ? await extractMenuSignals(page) :
      {};
    Object.assign(merged, pageSig);
  }
  return merged;
}
```

---

### Tool 3 — Network interceptor

**Scope:** Captures all XHR/fetch responses during page loads. Finds dynamically-loaded menu data, image CDN patterns, and third-party integration signals that are invisible in the static HTML.

**Setup:** Enable before any `page.goto()` calls in Phase 1:

```javascript
const interceptedResponses = [];

page.on('response', async (response) => {
  const url = response.url();
  const contentType = response.headers()['content-type'] || '';

  // Capture JSON API responses
  if (contentType.includes('application/json')) {
    try {
      const body = await response.json();
      interceptedResponses.push({ url, type: 'json', body });
    } catch (_) {}
  }

  // Capture image URLs (for CDN pattern analysis)
  if (contentType.startsWith('image/')) {
    interceptedResponses.push({ url, type: 'image', contentType });
  }
});
```

```javascript
async function extractFromNetwork(responses) {
  const signals = {};

  // ── JSON responses ────────────────────────────────────────────────────────
  const jsonResponses = responses.filter(r => r.type === 'json');

  for (const { url, body } of jsonResponses) {
    // Dynamic menu data (any JSON with items + prices)
    const hasItems = Array.isArray(body)
      ? body.some(item => item.price || item.preis || item.name)
      : body.items?.some?.(item => item.price || item.name);
    if (hasItems) {
      signals.has_dynamic_menu = true;
      signals.dynamic_menu_source = url;
      // Try to extract item count as a data quality signal
      const items = Array.isArray(body) ? body : (body.items || body.products || []);
      signals.dynamic_menu_item_count = items.length;
    }

    // Known menu platform APIs
    if (url.includes('holofood.de/api')) signals.menu_platform = 'holofood';
    if (url.includes('dish.co')) signals.menu_platform = 'dish';
    if (url.includes('orda.de/api')) signals.menu_platform = 'orda';
    if (url.includes('thefork.com')) signals.menu_platform = 'thefork';
    if (url.includes('lightspeed') || url.includes('letseat') || url.includes('flipdish'))
      signals.pos_integration = url.match(/(?:lightspeed|letseat|flipdish)/)?.[0];
  }

  // ── Image responses — CDN pattern analysis ───────────────────────────────
  const imageUrls = responses.filter(r => r.type === 'image').map(r => r.url);

  if (imageUrls.length > 0) {
    // Are images consistently square? Portrait? Landscape?
    // Infer from URL patterns (e.g. Cloudinary transforms: /w_400,h_400/c_fill/)
    const squarePattern = imageUrls.filter(u => /(?:c_fill|crop=fill|fit=crop)/.test(u) &&
      /(?:w_(\d+).*h_\1|h_(\d+).*w_\2)/.test(u));
    const portraitPattern = imageUrls.filter(u => /(?:w_\d+,h_\d+)/.test(u) && (() => {
      const m = u.match(/w_(\d+),h_(\d+)/);
      return m && parseInt(m[2]) > parseInt(m[1]);
    })());

    signals.image_crop_style = squarePattern.length > imageUrls.length * 0.5
      ? 'square'      // consistent square crops — use aspect-ratio: 1/1 for cards
      : portraitPattern.length > imageUrls.length * 0.4
      ? 'portrait'    // portrait crops — use aspect-ratio: 3/4 for cards
      : 'landscape';  // landscape or no consistent crop

    // CDN used — tells us about image quality/transform capabilities
    if (imageUrls.some(u => u.includes('cloudinary.com'))) signals.image_cdn = 'cloudinary';
    else if (imageUrls.some(u => u.includes('imgix.net'))) signals.image_cdn = 'imgix';
    else if (imageUrls.some(u => u.includes('res.cloudinary'))) signals.image_cdn = 'cloudinary';
  }

  return signals;
}
```

---

### Adding future tools

To add a new extraction tool to this pipeline:

1. Write an `async function extractFromXxx(input)` that returns a partial design signals object
2. Register it in the pipeline block with an appropriate confidence score:
   ```javascript
   signals.register('your-tool-name', await extractFromXxx(yourInput), 0.85);
   ```
3. Document what signals it provides and its confidence rationale

No other code changes are needed. The merger will automatically prefer higher-confidence values, and lower-confidence values fill gaps where the better tools returned nothing.

**Candidate future tools:**
- `screenshot-ai` — visual analysis of screenshots to detect aesthetic mood, whitespace density, and layout patterns that CSS measurements miss (confidence: 0.95 for aesthetic/mood signals)
- `css-file-parser` — download and parse all linked `.css` files for exact design token values, media query breakpoints, and animation definitions (confidence: 0.85)
- `google-pagespeed` — Lighthouse performance and accessibility signals; also captures font loading strategy (confidence: 0.75)
- `web-archive` — Wayback Machine snapshots to detect how the design evolved over time (confidence: 0.5 — historical, not current)

```javascript
// page type classification — run this on every discovered URL
function classifyPage(url, pageTitle, bodyText) {
  if (/menu|speise|karte|carte|card/i.test(url + pageTitle)) return 'menu';
  if (/about|uber|über|story|storia|nosotros|equipe/i.test(url + pageTitle)) return 'about';
  if (/contact|kontakt|reach|adress/i.test(url + pageTitle)) return 'contact';
  if (/lunch|mittag|midi|pranzo/i.test(url + pageTitle)) return 'lunch';
  if (/gallery|galerie|photos|fotos/i.test(url + pageTitle)) return 'gallery';
  return 'home'; // default / unrecognized
}
```

Run the following analysis on each page type. All pages also run the **global signals** block.

### Global signals — run on EVERY page

These should be consistent across the whole site. Take measurements on each page and record the most common value (the mode, not the first page seen).

```javascript
async function extractGlobalSignals(page) {
  return {
    // NAV: sticky/fixed? dark background?
    nav_style: await page.evaluate(() => {
      const nav = document.querySelector('nav, header nav, .navbar, .site-header');
      if (!nav) return 'static';
      const pos = getComputedStyle(nav).position;
      return pos === 'fixed' || pos === 'sticky' ? 'sticky-dark' : 'static';
    }),

    // FOOTER: column count, dark/light, social icons
    footer_style: await page.evaluate(() => {
      const footer = document.querySelector('footer, .site-footer');
      if (!footer) return null;
      const cols = getComputedStyle(footer).gridTemplateColumns;
      const colCount = cols ? cols.split(' ').filter(Boolean).length : 1;
      const bg = getComputedStyle(footer).backgroundColor;
      const isDark = [0,10,17,22,26,35].some(v => bg.includes(v + ','));
      return {
        columns: colCount > 2 ? 'multi-column' : colCount === 2 ? 'two-column' : 'single',
        dark: isDark,
        has_social_icons: !!(footer.querySelector('[href*="instagram"],[href*="facebook"],[href*="twitter"]')),
      };
    }),

    // COLOR DOMINANCE: is the brand color used boldly (large areas) or subtly?
    color_dominance: await page.evaluate((primary) => {
      let boldCount = 0, subtleCount = 0;
      document.querySelectorAll('*').forEach(el => {
        const bg = getComputedStyle(el).backgroundColor;
        if (bg && bg !== 'rgba(0, 0, 0, 0)' && el.textContent.includes(primary.slice(1))) return;
        // rough match: check if computed color contains the RGB values
        const rect = el.getBoundingClientRect();
        if (rect.height > 80 && getComputedStyle(el).backgroundColor.includes(primary.slice(1).toLowerCase())) {
          boldCount++;
        } else if (getComputedStyle(el).color.includes(primary.slice(1).toLowerCase())) {
          subtleCount++;
        }
      });
      return boldCount > 2 ? 'bold' : 'subtle';
    }, content.brand.primary_color || '#000000'),

    // TYPOGRAPHY SCALE: heading:body size ratio
    typography_scale: await page.evaluate(() => {
      const h1 = document.querySelector('h1');
      const body = document.body;
      if (!h1 || !body) return 'editorial';
      const h1Size = parseFloat(getComputedStyle(h1).fontSize);
      const bodySize = parseFloat(getComputedStyle(body).fontSize) || 16;
      const ratio = h1Size / bodySize;
      return ratio > 5 ? 'display' : ratio > 3 ? 'editorial' : 'moderate';
    }),

    // DECORATIVE ELEMENTS
    decorative_elements: await page.evaluate(() => {
      const found = [];
      const html = document.documentElement.outerHTML;
      // CJK characters in headings
      const headingText = [...document.querySelectorAll('h1,h2,h3')].map(h => h.textContent).join('');
      if (/[一-鿿぀-ヿ가-힯]/.test(headingText)) found.push('cultural-script');
      // Grain texture
      if (html.includes('feTurbulence') || html.includes('feDisplacementMap')) found.push('grain-texture');
      // Decorative dividers
      if (document.querySelector('[class*="rule"],[class*="divider"],[class*="separator"]')) found.push('decorative-rules');
      // Watermark-scale characters (opacity + large size)
      const bigChar = [...document.querySelectorAll('*')].find(el => {
        const fs = parseFloat(getComputedStyle(el).fontSize);
        const op = parseFloat(getComputedStyle(el).opacity);
        return fs > 120 && op < 0.2 && el.textContent.trim().length <= 2;
      });
      if (bigChar) found.push('watermark-character');
      return found;
    }),
  };
}
```

### Home page signals

```javascript
async function extractHomeSignals(page) {
  const signals = {};

  // Hero treatment
  const heroEl = await page.$('.hero, [class*="hero"], [class*="banner"], header section, .home-hero');
  if (heroEl) {
    const hasBgImg = await page.evaluate(el =>
      getComputedStyle(el).backgroundImage !== 'none', heroEl);
    const children = await heroEl.$$(':scope > *');
    const childWidths = await page.evaluate(children => children.map(c => c.getBoundingClientRect().width), children);
    const isSplit = children.length === 2 && Math.abs(childWidths[0] - childWidths[1]) < childWidths[0] * 0.3;
    signals.hero_treatment = hasBgImg ? 'full-bleed-photo' : isSplit ? 'split' : 'minimal';

    // Hero text micro-aesthetic
    const h1 = await heroEl.$('h1');
    if (h1) {
      signals.hero_text_style = await page.evaluate(el => ({
        has_eyebrow: !!el.previousElementSibling &&
          parseFloat(getComputedStyle(el.previousElementSibling).fontSize) < 14,
        text_transform: getComputedStyle(el).textTransform,
        subtitle_treatment: (() => {
          const sub = el.nextElementSibling;
          return sub ? (parseFloat(getComputedStyle(sub).opacity) < 0.7 ? 'muted' : 'prominent') : 'none';
        })(),
      }), h1);
    }

    // CTA button style
    const cta = await heroEl.$('a[class*="btn"],a[class*="button"],a[class*="cta"]');
    if (cta) {
      signals.cta_button_style = await page.evaluate(el => {
        const hasBg = getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)';
        const hasBorder = getComputedStyle(el).borderWidth !== '0px';
        return hasBg && !hasBorder ? 'filled' : hasBorder && !hasBg ? 'outline' : 'filled-border';
      }, cta);
    }
  }

  // Section ordering: what comes after the hero?
  signals.section_emphasis = await page.evaluate(() => {
    const sections = [...(document.querySelector('main,body')?.children || [])];
    const menuIdx = sections.findIndex(s => /menu|speise|card/i.test(s.className + s.id));
    const storyIdx = sections.findIndex(s => /about|story|uber|über/i.test(s.className + s.id));
    return menuIdx !== -1 && menuIdx < storyIdx ? 'menu-first' : 'story-first';
  });

  // Features bar: does the homepage have an icon-strip section?
  signals.has_features_bar = !!(await page.$('[class*="features"],[class*="highlights"],[class*="icons-bar"]'));

  return signals;
}
```

### About page signals

```javascript
async function extractAboutSignals(page) {
  const signals = {};

  // Layout: centered prose or two-column with sidebar?
  const aboutSection = await page.$('[class*="about"],[class*="story"],[class*="uber"]');
  if (aboutSection) {
    const cols = await page.evaluate(el =>
      getComputedStyle(el).gridTemplateColumns, aboutSection);
    signals.about_layout = cols && cols.split(' ').length >= 2 ? 'two-column' : 'centered';

    // Paragraph micro-aesthetic
    const p = await aboutSection.$('p');
    if (p) {
      signals.about_text_style = await page.evaluate(el => ({
        line_height_ratio: parseFloat(getComputedStyle(el).lineHeight) /
          parseFloat(getComputedStyle(el).fontSize),
        has_signature: !!document.querySelector('[class*="signature"],[class*="owner"],[class*="chef"]'),
        paragraph_spacing: parseFloat(getComputedStyle(el).marginBottom),
      }), p);
    }
  }

  return signals;
}
```

### Menu page signals

```javascript
async function extractMenuSignals(page) {
  const signals = {};

  // Photo treatment (macro)
  const gridEl = await page.$('[class*="grid"],[class*="gallery"],[class*="card-list"]');
  if (gridEl) {
    const cols = await page.evaluate(el => {
      const c = getComputedStyle(el).gridTemplateColumns;
      return c ? c.split(' ').filter(Boolean).length : 1;
    }, gridEl);
    signals.photo_treatment = cols >= 3 ? 'card-grid' : cols === 2 ? 'editorial' : 'strips';
  }

  // Section header style
  const sectionH = await page.$('[class*="section"] h2,[class*="category"] h2,[class*="menu"] h2');
  if (sectionH) {
    signals.section_header_style = await page.evaluate(el => {
      const fs = parseFloat(getComputedStyle(el).fontSize);
      const hasEyebrow = !!el.previousElementSibling &&
        parseFloat(getComputedStyle(el.previousElementSibling).fontSize) < 14;
      return fs > 48 ? 'display-scale' : hasEyebrow ? 'eyebrow-plus-title' : 'standard';
    }, sectionH);
  }

  // Menu item card micro-aesthetic
  const itemEl = await page.$('[class*="menu-item"],[class*="dish"],[class*="food-item"],[class*="product"]');
  if (itemEl) {
    const img = await itemEl.$('img');
    const nameEl = await itemEl.$('[class*="title"],[class*="name"],h3,h4');

    if (img && nameEl) {
      const textOverImage = await page.evaluate((img, text) => {
        const ir = img.getBoundingClientRect();
        const tr = text.getBoundingClientRect();
        return tr.y >= ir.y && tr.y <= ir.y + ir.height;
      }, img, nameEl);
      signals.menu_card_text_position = textOverImage ? 'overlay' : 'below';
    } else {
      signals.menu_card_text_position = img ? 'overlay' : 'text-only';
    }

    // Price display
    const priceEl = await itemEl.$('[class*="price"],[class*="preis"],[class*="cost"]');
    if (priceEl) {
      signals.menu_price_style = await page.evaluate(el => {
        const hasBg = getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)';
        const fs = parseFloat(getComputedStyle(el).fontSize);
        const parentFs = parseFloat(getComputedStyle(el.parentElement).fontSize);
        return hasBg ? 'badge' : fs >= parentFs ? 'large-inline' : 'subtle-inline';
      }, priceEl);
    }

    // Item numbers visible?
    signals.menu_item_numbers = await page.evaluate(el => {
      const text = el.textContent.trim();
      return /^\d{2,3}[\s\.\-\)]/.test(text);
    }, itemEl);

    // Bilingual weight
    signals.bilingual_weight = await page.evaluate(el => {
      const allText = el.querySelectorAll('p,span,h3,h4,div');
      const sizes = [...allText].map(t => parseFloat(getComputedStyle(t).fontSize)).filter(Boolean);
      if (sizes.length < 2) return 'equal';
      const spread = Math.max(...sizes) - Math.min(...sizes);
      return spread < 4 ? 'equal' : 'primary-secondary';
    }, itemEl);
  }

  return signals;
}
```

### Contact page signals

```javascript
async function extractContactSignals(page) {
  const signals = {};

  const hoursEl = await page.$('[class*="hours"],[class*="opening"],[class*="offnungszeit"],[class*="horaire"]');
  if (hoursEl) {
    signals.hours_display_style = await page.evaluate(el => {
      const rows = el.querySelectorAll('tr,[class*="row"],[class*="item"]');
      const usesDividers = [...rows].some(r => getComputedStyle(r).borderBottomWidth !== '0px');
      const isGrid = getComputedStyle(el).display === 'grid';
      return {
        layout: isGrid ? 'two-column-grid' : rows.length > 0 ? 'row-list' : 'prose',
        uses_dividers: usesDividers,
      };
    }, hoursEl);
  }

  // Does the contact page have a map?
  signals.has_map = !!(await page.$('iframe[src*="maps"],iframe[src*="google"],.map-container,[class*="map"]'));

  // Is there a contact form?
  signals.has_contact_form = !!(await page.$('form,[class*="contact-form"],[class*="wpcf7"]'));

  return signals;
}
```

### Aggregation

Visit every page in the discovered nav URL list. Classify each, run the appropriate analysis, merge results:

```javascript
const design = {};

// Global signals — run on every page, take the mode
const globalSamples = [];
for (const url of allDiscoveredUrls) {
  await page.goto(url, { waitUntil: 'domcontentloaded' });
  globalSamples.push(await extractGlobalSignals(page));
}
// Merge: for each global field, take the most common value across pages
Object.assign(design, mergeByMode(globalSamples));

// Page-specific signals — run once on the right page type
for (const url of allDiscoveredUrls) {
  await page.goto(url, { waitUntil: 'domcontentloaded' });
  const pageType = classifyPage(url, await page.title(), await page.evaluate(() => document.body.innerText.slice(0, 200)));

  if (pageType === 'home')    Object.assign(design, await extractHomeSignals(page));
  if (pageType === 'about')   Object.assign(design, await extractAboutSignals(page));
  if (pageType === 'menu')    Object.assign(design, await extractMenuSignals(page));
  if (pageType === 'contact') Object.assign(design, await extractContactSignals(page));
  // gallery, lunch pages: run extractMenuSignals (same photo/card logic applies)
  if (pageType === 'gallery' || pageType === 'lunch') Object.assign(design, await extractMenuSignals(page));
}
```

Write the result into `content.json`:

```json
"design": {
  "hero_treatment": "full-bleed-photo",
  "color_dominance": "bold",
  "nav_style": "sticky-dark",
  "section_emphasis": "menu-first",
  "decorative_elements": ["cultural-script", "watermark-character", "grain-texture"],
  "typography_scale": "display",

  "hero_text_style": {
    "multiline": true,
    "has_eyebrow": true,
    "subtitle_treatment": "muted",
    "text_transform": "none"
  },
  "cta_button_style": "outline",

  "about_layout": "centered",
  "about_text_style": {
    "line_height_ratio": 1.9,
    "has_signature": false,
    "paragraph_spacing": 18
  },

  "photo_treatment": "card-grid",
  "section_header_style": "eyebrow-plus-title",
  "menu_card_text_position": "overlay",
  "menu_price_style": "subtle-inline",
  "menu_item_numbers": true,
  "bilingual_weight": "primary-secondary",

  "hours_display_style": {
    "layout": "two-column-grid",
    "uses_dividers": true
  },
  "has_map": true,
  "has_contact_form": true,
  "has_features_bar": false,
  "footer_style": {
    "columns": "single",
    "dark": true,
    "has_social_icons": true
  }
}
```

```javascript
// Run after the existing Playwright scrape — reuse the same page object
const design = {};

// 1. HERO TREATMENT
// How is the above-fold section structured?
const heroEl = await page.$('.hero, [class*="hero"], [class*="banner"], header section');
if (heroEl) {
  const style = await page.evaluate(el => getComputedStyle(el), heroEl);
  const hasBgImage = style.backgroundImage && style.backgroundImage !== 'none';
  const heroText = await heroEl.$('.hero-text, [class*="hero-content"], [class*="hero-inner"]');
  const textAlign = heroText ? await page.evaluate(el => getComputedStyle(el).textAlign, heroText) : 'left';
  // Check for 50/50 split: hero has two equal children
  const children = await heroEl.$$(':scope > *');
  const isSplit = children.length === 2 && /* both children ~50% width */ true;

  design.hero_treatment = hasBgImage
    ? 'full-bleed-photo'          // photo fills hero, text overlaid
    : isSplit
    ? 'split'                     // text left, image right (or vice versa)
    : 'minimal';                  // text-dominant, decorative image only
}

// 2. COLOR DOMINANCE
// Is the primary color used boldly (large backgrounds) or subtly (accents/borders only)?
const primaryColor = content.brand.primary_color; // already extracted
const boldUsages = await page.evaluate((color) => {
  const all = document.querySelectorAll('*');
  let boldCount = 0, accentCount = 0;
  all.forEach(el => {
    const bg = getComputedStyle(el).backgroundColor;
    if (bg.includes(color)) {
      // Bold = background on sections/headers/buttons with >80px height
      if (el.offsetHeight > 80) boldCount++;
      else accentCount++;
    }
  });
  return { bold: boldCount, accent: accentCount };
}, primaryColor);
design.color_dominance = boldUsages.bold > 2 ? 'bold' : 'subtle';
// bold  → primary color used as full-section background, large CTAs
// subtle → primary color used only for borders, prices, hover states

// 3. NAVIGATION STYLE
const nav = await page.$('nav, header nav, .navbar');
if (nav) {
  const navStyle = await page.evaluate(el => ({
    position: getComputedStyle(el).position,
    bgColor: getComputedStyle(el).backgroundColor,
  }), nav);
  design.nav_style = navStyle.position === 'fixed' || navStyle.position === 'sticky'
    ? 'sticky-dark'
    : 'static';
}

// 4. PHOTO TREATMENT on the menu/gallery pages
// How are dish/food photos displayed — card grid, editorial, full-width strips?
// Navigate to the menu page if not already there
const menuPage = await page.$('a[href*="menu"], a[href*="speise"], a[href*="card"]');
if (menuPage) await menuPage.click();
const photoContainers = await page.$$('[class*="grid"], [class*="gallery"], [class*="card"]');
const columnCounts = await page.evaluate(els => els.map(el => {
  const cols = getComputedStyle(el).gridTemplateColumns;
  return cols ? cols.split(' ').length : 1;
}), photoContainers);
const maxCols = Math.max(...columnCounts, 1);
design.photo_treatment = maxCols >= 3
  ? 'card-grid'         // 3-4 col grid of equal-size photo cards
  : maxCols === 2
  ? 'editorial'         // asymmetric 2-col (one large, one smaller)
  : 'strips';           // full-width sequential photos

// 5. ABOUT SECTION LAYOUT
const aboutEl = await page.$('[class*="about"], [class*="story"], [class*="uber"], [id*="about"]');
if (aboutEl) {
  const cols = await page.evaluate(el => getComputedStyle(el).gridTemplateColumns, aboutEl);
  design.about_layout = cols && cols.split(' ').length >= 2
    ? 'two-column'    // text left, sidebar/photo right
    : 'centered';     // single centered prose column
}

// 6. DECORATIVE ELEMENTS
// Does the site use visual ornaments beyond color and photos?
design.decorative_elements = [];
const pageText = await page.content();
// Chinese/Japanese/Korean characters in headings → decorative script
if (/[一-鿿぀-ゟ゠-ヿ가-힯]/.test(
  await page.evaluate(() => document.querySelector('h1,h2,h3')?.textContent || '')
)) {
  design.decorative_elements.push('cultural-script');
}
// Grain texture or SVG noise filters
if (pageText.includes('feTurbulence') || pageText.includes('feDisplacementMap')) {
  design.decorative_elements.push('grain-texture');
}
// Gold/colored horizontal rules
if (await page.$('[class*="rule"], [class*="divider"], [class*="separator"]')) {
  design.decorative_elements.push('decorative-rules');
}
// Large watermark/background characters (oversized single characters in CSS)
if (await page.evaluate(() => {
  const bigs = [...document.querySelectorAll('*')].filter(el => {
    const fs = parseFloat(getComputedStyle(el).fontSize);
    const content = getComputedStyle(el, '::before').content || '';
    return fs > 100 || (el.textContent.trim().length === 1 && fs > 80);
  });
  return bigs.length > 0;
})) {
  design.decorative_elements.push('watermark-character');
}

// 7. TYPOGRAPHY MOOD (complements font names already extracted)
const h1Size = await page.evaluate(() => {
  const h1 = document.querySelector('h1');
  return h1 ? parseFloat(getComputedStyle(h1).fontSize) : 40;
});
const bodySize = await page.evaluate(() => {
  return parseFloat(getComputedStyle(document.body).fontSize) || 16;
});
design.typography_scale = h1Size / bodySize > 5
  ? 'display'     // very large cinematic headings (>5× body size)
  : h1Size / bodySize > 3
  ? 'editorial'   // large but conventional (3–5× body size)
  : 'moderate';   // standard proportions (<3×)

// 8. SECTION ORDERING — what comes immediately after the hero?
const sections = await page.evaluate(() => {
  const main = document.querySelector('main, #content, .site-content, body');
  if (!main) return [];
  return [...main.children].slice(0, 6).map(el => ({
    tag: el.tagName,
    classes: el.className,
    id: el.id,
    hasPhotos: el.querySelectorAll('img').length > 0,
    hasText: (el.textContent || '').trim().length > 100,
  }));
});
const menuIndex = sections.findIndex(s => /menu|speise|card/i.test(s.classes + s.id));
const storyIndex = sections.findIndex(s => /about|story|uber|über/i.test(s.classes + s.id));
design.section_emphasis = menuIndex < storyIndex && menuIndex !== -1
  ? 'menu-first'
  : 'story-first';

// 9. HERO COMPONENT MICRO-AESTHETIC
// How is the hero text presented — beyond just full-bleed vs split?
const heroTextEl = await page.$('.hero h1, [class*="hero"] h1, [class*="banner"] h1');
if (heroTextEl) {
  const heroTextStyle = await page.evaluate(el => ({
    fontSize: parseFloat(getComputedStyle(el).fontSize),
    fontWeight: getComputedStyle(el).fontWeight,
    lineHeight: getComputedStyle(el).lineHeight,
    textTransform: getComputedStyle(el).textTransform,
    hasSubtitle: !!el.nextElementSibling,
    subtitleOpacity: el.nextElementSibling
      ? getComputedStyle(el.nextElementSibling).opacity
      : null,
  }), heroTextEl);

  design.hero_text_style = {
    // Is the restaurant name broken across multiple lines intentionally?
    multiline: heroTextStyle.lineHeight !== 'normal' &&
      parseFloat(heroTextStyle.lineHeight) < heroTextStyle.fontSize * 1.1
      ? true : false,
    // Is there a small eyebrow label above the main h1?
    has_eyebrow: await page.evaluate(el => {
      const prev = el.previousElementSibling;
      return prev && parseFloat(getComputedStyle(prev).fontSize) < 14;
    }, heroTextEl),
    // Is the tagline/subtitle subdued or prominent?
    subtitle_treatment: heroTextStyle.subtitleOpacity < 0.7 ? 'muted' : 'prominent',
    text_transform: heroTextStyle.textTransform, // 'uppercase', 'none', etc.
  };
}

// CTA BUTTON STYLE on the hero
const heroCtaEl = await page.$('.hero a, [class*="hero"] a[class*="btn"], [class*="hero"] a[class*="button"]');
if (heroCtaEl) {
  const ctaStyle = await page.evaluate(el => ({
    hasBg: getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)',
    hasBorder: getComputedStyle(el).borderWidth !== '0px',
    borderRadius: getComputedStyle(el).borderRadius,
    textTransform: getComputedStyle(el).textTransform,
    letterSpacing: getComputedStyle(el).letterSpacing,
  }), heroCtaEl);
  design.cta_button_style = ctaStyle.hasBg && !ctaStyle.hasBorder
    ? 'filled'          // solid background color
    : ctaStyle.hasBorder && !ctaStyle.hasBg
    ? 'outline'         // border only, transparent background
    : 'filled-border';  // both (common for primary + secondary CTA pairs)
}

// 10. ABOUT/STORY SECTION MICRO-AESTHETIC
const aboutTextEl = await page.$('[class*="about"] p, [class*="story"] p');
if (aboutTextEl) {
  design.about_text_style = await page.evaluate(el => ({
    // Large first letter (drop cap)?
    drop_cap: getComputedStyle(el, '::first-letter').fontSize !== getComputedStyle(el).fontSize,
    // Paragraph line-height — spacious or compact reading?
    line_height_ratio: parseFloat(getComputedStyle(el).lineHeight) /
      parseFloat(getComputedStyle(el).fontSize),
    // Is there a signature/sign-off at the bottom?
    has_signature: !!document.querySelector('[class*="signature"], [class*="owner"]'),
  }), aboutTextEl);
}

// 11. INFO/CONTACT SECTION MICRO-AESTHETIC (hours, address display)
const hoursEl = await page.$('[class*="hours"], [class*="opening"], [class*="offnungszeiten"]');
if (hoursEl) {
  design.hours_display_style = await page.evaluate(el => {
    const rows = el.querySelectorAll('tr, [class*="row"], [class*="item"]');
    const usesDividers = [...rows].some(r =>
      getComputedStyle(r).borderBottomWidth !== '0px');
    const usesGrid = getComputedStyle(el).display === 'grid';
    return {
      layout: usesGrid ? 'two-column-grid' : rows.length > 0 ? 'row-list' : 'prose',
      uses_dividers: usesDividers,
    };
  }, hoursEl);
}

// 12. FOOTER MICRO-AESTHETIC
const footerEl = await page.$('footer, .site-footer');
if (footerEl) {
  design.footer_style = await page.evaluate(el => {
    const cols = getComputedStyle(el).gridTemplateColumns ||
      getComputedStyle(el).columns;
    const colCount = cols ? cols.split(' ').filter(c => c !== '').length : 1;
    const bgColor = getComputedStyle(el).backgroundColor;
    const isDark = bgColor.includes('0, 0, 0') ||
      bgColor.includes('35, 35, 35') || bgColor.includes('17, 17, 17') ||
      bgColor.includes('10, 10');
    return {
      columns: colCount > 2 ? 'multi-column' : colCount === 2 ? 'two-column' : 'single',
      dark: isDark,
      has_social_icons: !!el.querySelector('[class*="instagram"], [class*="facebook"], [href*="instagram"], [href*="facebook"]'),
    };
  }, footerEl);
}

// 13. MENU CARD COMPONENT STYLE
// Navigate to the menu page and analyze how individual items are presented.
// This drives the micro-aesthetic of the rebuilt menu — not just the container grid,
// but the visual hierarchy within each dish card.

// Find a representative menu item card on the page
const menuItemEl = await page.$('[class*="menu-item"], [class*="dish"], [class*="food-item"], [class*="product-item"]');
if (menuItemEl) {
  // How is text positioned relative to photo?
  const imgInCard = await menuItemEl.$('img');
  const textInCard = await menuItemEl.$('[class*="title"], [class*="name"], h3, h4');
  if (imgInCard && textInCard) {
    const imgRect = await imgInCard.boundingBox();
    const textRect = await textInCard.boundingBox();
    const textIsOverImage = textRect && imgRect &&
      textRect.y >= imgRect.y && textRect.y <= imgRect.y + imgRect.height;
    design.menu_card_text_position = textIsOverImage ? 'overlay' : 'below';
  } else {
    design.menu_card_text_position = imgInCard ? 'overlay' : 'text-only';
  }

  // How is the price displayed?
  const priceEl = await menuItemEl.$('[class*="price"], [class*="preis"]');
  if (priceEl) {
    const priceStyle = await page.evaluate(el => ({
      fontSize: getComputedStyle(el).fontSize,
      fontWeight: getComputedStyle(el).fontWeight,
      hasBg: getComputedStyle(el).backgroundColor !== 'rgba(0, 0, 0, 0)',
      color: getComputedStyle(el).color,
    }), priceEl);
    design.menu_price_style = priceStyle.hasBg
      ? 'badge'       // price in a colored pill/box
      : parseFloat(priceStyle.fontSize) > 18
      ? 'large-inline' // price displayed large, same visual weight as dish name
      : 'subtle-inline'; // price shown smaller, subordinate to name
  }
}

// Does the site show item numbers (e.g. "201 Pekingente")?
const itemNumbers = await page.evaluate(() => {
  const items = document.querySelectorAll('[class*="menu-item"], [class*="dish"]');
  let numbered = 0;
  items.forEach(item => {
    if (/^\d{2,3}[\s\.\-]/.test((item.textContent || '').trim())) numbered++;
  });
  return numbered > 3;
});
design.menu_item_numbers = itemNumbers; // true → show item numbers on cards

// Bilingual text weight: are both languages visually equal, or is one dominant?
const bilingualItems = await page.evaluate(() => {
  const items = document.querySelectorAll('[class*="menu-item"], [class*="dish"]');
  let equalWeight = 0, differentWeight = 0;
  items.forEach(item => {
    const textEls = item.querySelectorAll('p, span, div, h3, h4');
    const sizes = [...textEls].map(el => parseFloat(getComputedStyle(el).fontSize));
    if (sizes.length >= 2) {
      const diff = Math.max(...sizes) - Math.min(...sizes);
      if (diff < 3) equalWeight++;
      else differentWeight++;
    }
  });
  return equalWeight > differentWeight ? 'equal' : 'primary-secondary';
});
design.bilingual_weight = bilingualItems;
// equal           → both languages same font size (shown as peers)
// primary-secondary → one language large/bold, other smaller/muted (DE primary, ZH secondary or vice versa)

// Section header style: how are category names displayed?
const sectionHeaderEl = await page.$('[class*="section-title"], [class*="category-title"], [class*="menu-section"] h2');
if (sectionHeaderEl) {
  const headerStyle = await page.evaluate(el => ({
    fontSize: parseFloat(getComputedStyle(el).fontSize),
    fontFamily: getComputedStyle(el).fontFamily,
    hasEyebrow: !!el.previousElementSibling && parseFloat(getComputedStyle(el.previousElementSibling).fontSize) < 14,
  }), sectionHeaderEl);
  design.section_header_style = headerStyle.fontSize > 48
    ? 'display-scale'      // very large section titles (cinematic)
    : headerStyle.hasEyebrow
    ? 'eyebrow-plus-title' // small label above, large heading below
    : 'standard';          // regular heading size
}```

Write the result into `content.json`:

```json
"design": {
  "hero_treatment": "full-bleed-photo",
  "color_dominance": "bold",
  "nav_style": "sticky-dark",
  "section_emphasis": "menu-first",
  "decorative_elements": ["cultural-script", "watermark-character", "grain-texture"],
  "typography_scale": "display",

  "hero_text_style": {
    "multiline": true,
    "has_eyebrow": true,
    "subtitle_treatment": "muted",
    "text_transform": "none"
  },
  "cta_button_style": "outline",

  "about_layout": "centered",
  "about_text_style": {
    "drop_cap": false,
    "line_height_ratio": 1.9,
    "has_signature": false
  },

  "photo_treatment": "card-grid",
  "section_header_style": "eyebrow-plus-title",
  "menu_card_text_position": "overlay",
  "menu_price_style": "subtle-inline",
  "menu_item_numbers": true,
  "bilingual_weight": "primary-secondary",

  "hours_display_style": {
    "layout": "two-column-grid",
    "uses_dividers": true
  },
  "footer_style": {
    "columns": "single",
    "dark": true,
    "has_social_icons": true
  }
}
```

If Playwright is not available or the page fails to load, write `"design": null` and the content skill will fall back to sensible defaults.

---

## Phase 9 — Capture the source's DESIGN DNA (added from the Drei Chinesen build)

The signal pipeline above captures *treatments*, but a faithful transformation also needs the source's literal design DNA. Capture these into `content.json → design` and `layout_signature`. **Do this with a rendered browser (Playwright), not curl** — colours, margins, and patterns only exist after CSS applies.

1. **Theme (CRITICAL — get this right first):** read `getComputedStyle(document.body).backgroundColor` AND the background of each top-level `.et_pb_section` / `<section>`. Set `design.theme = "dark"` if the dominant backgrounds are dark. **Never assume light** — assuming light on a dark site (as happened on Drei Chinesen) breaks the entire build and forces a redo.
2. **Per-section background map + colour ratio:** record each section's bg colour in order (e.g. `["#141417 header","#303030 hero","#303030 cards","#d8d8d8 light-band","#000 gallery","#000 cta"]`). The *ratio* (mostly dark + one accent band + one light band) is the thing to reproduce.
3. **Container + margins:** record `max-width` of content rows and the left/right margin per section — sites vary margins by section; reproduce them rather than going full-bleed everywhere.
4. **Decorative patterns:** detect `.et_pb_background_pattern` (Divi) or any tiled SVG/texture. Extract the **full SVG data-URL**, its `background-size`, and **which sections** carry it + the fill/opacity. Store in `design.patterns`. (Drei Chinesen used a `rgba(255,255,255,0.1–0.15)` wave on the orange band + black sections.)
5. **Section-specific photos:** download the *exact* image used as the hero background and any section background (esp. the bottom/CTA section — scroll to it first; Divi lazy-loads parallax backgrounds). Save them and record `media.hero_photo` / `media.cta_photo` by filename. Reusing the source's real photos is what makes it read as a transformation.
6. **Section format / animation:** classify the gallery/Impressionen section — `et_pb_slider`/`swiper`/`slick` ⇒ `slider`, else `grid`. Record `design.gallery_format`. Note `data-animation-style` values (zoom/fade) so the rebuild keeps the motion.
7. **Accent colour from CSS variables:** prefer `--gcid-link-color` / `--*-accent` / `:root` custom properties and link-hover colour. Do NOT trust button background (Divi buttons are often black/transparent and gave a wrong accent on Drei Chinesen).
8. **Favicon — ALWAYS capture it, and RENDER it (don't judge by filename).** Read `<link rel="icon">` / `apple-touch-icon` AND fetch `/favicon.ico`. Download the file and **render it to an image** to see what it actually is — on Drei Chinesen the icon was named `no-logo-plain.svg` and was dismissed as a placeholder, but it rendered as a **burgundy star** (`#99003a`). Never assume from the filename. Save it (e.g. `media/favicon.*`) and record `media.favicon`. The build must reuse the original's favicon.

### Robustness gotchas (verified on Drei Chinesen — a Divi site)
- **Price format varies:** `EUR 9,50`, `9,50 €`, `€ 9,50`. Match `/(?:EUR|€)\s*([0-9]+(?:[.,][0-9]{2})?)/` and the reverse.
- **Menu markup is inconsistent even within one site:** one page used `<p>` streams, another used `.drinks` divs. Don't rely on one selector — read an ordered text-unit stream (headers + `.et_pb_text_inner` lines), split into dishes on each price token, and de-dupe header text that also appears as a styled line. Handle multi-price items (pot sizes) and drop column labels ("1 Pers.") and legend tokens ("scharf/vegan").
- **Bilingual names:** capture native-script name (CJK/Arabic/etc.) and Latin name as separate fields (`name`, `name_zh`).
- **Contact is often plain footer text**, not `tel:`/`mailto:` links — parse the footer text for phone/address/email, and parse hours patterns ("TÄGLICH AUSSER MITTWOCH 12:00–15:00").
- **Reservation may be a widget** (e.g. DISH `reservation.dish.co` iframe), not a link — capture the iframe `src` into `reservation.widget_src` **and its `height`** into `reservation.widget_height` (the original embeds it at a proven height — DISH is cross-origin and won't auto-resize, so reusing the source height avoids a big empty gap; Drei Chinesen used 450px). Note: the widget is the restaurant's **live** booking account — real submissions create real reservations; never test-submit.
- **Page inventory:** a site often has more than the default 4 pages (Drei Chinesen had 6, incl. a separate Getränkekarte the old workflow would have dropped). Capture every nav page + its anchors.
- **Read the FOOTER too, not just the nav** — legal pages live there. **Always capture `Impressum` and `Datenschutz`** (and any AGB/privacy links) from the footer and extract their full content. The page-inventory must scan footer links, or these get silently dropped (they did on Drei Chinesen). **Impressum is legally mandatory in Germany (§ 5 DDG (ex-TMG, replaced 2024))** and Datenschutz under DSGVO — a restaurant site without them is non-compliant. Save their content (e.g. `legal/impressum.json`, `legal/datenschutz.json`) — the Impressum carries the real operator name, address, USt-IdNr, which must be preserved verbatim.
