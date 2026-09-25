---
name: seo-optimise
description: >
  Audit a site's on-page SEO and discoverability (titles, meta

  descriptions, canonical URLs, Open Graph/Twitter cards, sitemap,

  robots.txt, JSON-LD structured data, breadcrumbs, IndexNow), report findings
  as a

  prioritised table, then fix them one area at a time. Framework-agnostic:

  detects the stack and adapts the injection mechanism.
argument-hint: '[--audit-only | --fix-only | <path>]'
---

# SEO & Discoverability Optimisation

Audit on-page SEO, report findings ranked by impact, then fix them one
area at a time. The metadata Google reads is identical on every stack —
only *where you inject it* changes. This skill audits generically, detects
the stack once, and adapts the mechanism.

## Flags

```text
/seo-optimise              # Full audit + interactive fix (default)
/seo-optimise --audit-only # Report findings, no changes
/seo-optimise --fix-only   # Skip audit, apply known pending fixes
/seo-optimise src/         # Scope audit to a specific path
```

---

## Phase 0 — Setup

### 0.1 Detect the stack
Identify how pages are produced so the fix phase targets the right place:

```bash
ls astro.config.* next.config.* nuxt.config.* gatsby-config.* \
   config.toml config.yaml _config.yml hugo.toml \
   composer.json wp-config.php Gemfile 2>/dev/null
ls package.json 2>/dev/null && cat package.json 2>/dev/null | grep -E '"(astro|next|nuxt|gatsby|@11ty|eleventy|svelte|vue)"'
```

Map the result to a mechanism (see the table in Phase 3.0). If nothing
matches, treat it as hand-authored static HTML.

### 0.2 Find the head chokepoint
Locate the single shared template/partial every page renders through —
this is where almost every fix belongs, driven by per-page values:

```bash
grep -rln "<head" --include="*.html" --include="*.php" --include="*.astro" \
  --include="*.jsx" --include="*.tsx" --include="*.vue" --include="*.erb" \
  --include="*.liquid" --include="*.njk" . | grep -vi node_modules
```

If there is no shared layout (loose `.html` files), note that fixes must be
applied per file or a shared include introduced.

### 0.3 List pages and their roles
Enumerate routes/pages. Tag each as **home**, **hub/listing**, or **leaf
content** — roles drive the JSON-LD `@type` and breadcrumb depth later.

### 0.4 Confirm the production origin
Ask the user for the canonical URL (e.g. `https://example.com`). Required
for `<link rel="canonical">`, the sitemap, and absolute OG image URLs.
**Do not guess it.**

### 0.5 Check available tools (for OG image generation)
If the stack has no build-time image pipeline, the OG image is generated
with a CLI tool. Detect what's present (mirrors `/img-optimise`):

```bash
python3 -c "from PIL import Image; print('pillow ok')" 2>/dev/null
which magick convert cwebp sips 2>/dev/null
```

---

## Phase 1 — Audit

Grep the layout and pages; record present/absent for each item. These are
stack-neutral (they inspect source or rendered HTML).

**Set `<scope>` to the rendered output for any site with a build step** —
point it at the build dir (`dist/`, `_site/`, `public/`, `.next/`), not the
source tree, so the audit reflects what crawlers actually receive. Build
first if the output is stale. Only audit source directly for hand-authored
static HTML with no build.

```bash
grep -rn "<title>\|name=\"description\"\|rel=\"canonical\"" <scope>
grep -rn "og:\|twitter:" <scope>
grep -rn "application/ld+json\|schema.org" <scope>
grep -rn "<html[^>]*lang=" <scope>
grep -rn "<h1\|data-nosnippet" <scope>                             # description a restated h1? boilerplate excluded?
ls public/robots.txt static/robots.txt robots.txt 2>/dev/null
find . -name "sitemap*.xml" ! -path "*/node_modules/*" 2>/dev/null
grep -rln "lastmod" --include="sitemap*.xml" . 2>/dev/null        # sitemap freshness hints?
find . -maxdepth 3 -regextype posix-extended -regex '.*/[0-9a-fA-F]{8,}\.txt' \
  ! -path "*/node_modules/*" 2>/dev/null                          # IndexNow key file present?
```

If the site has a build step, also audit the **built output** (e.g.
`dist/`, `.next/`, `public/`, `_site/`) — source can look right while the
rendered HTML is missing values.

### Checklist

| Area | What "good" looks like |
|---|---|
| **Title** | Unique per page, descriptive, ~50–60 chars, brand suffix. No bare domain as the home title, and no internal word nobody searches with. A leaf title carries what people type: the parent (`Record by Artist`), and the kind when two entity types can share a name. A search results page names its query. See 3.10. |
| **Meta description** | Unique per page, specific, up to ~160 chars. Length is not the test: a short line with one real fact beats a long one padded with a tail every page shares. Not duplicated, not missing, **not the title restated**, and still true of what the page does today. See 3.10. **Not the page's `<h1>` restated** — an engine that reads the description as a repeat of the heading discards it and writes its own. Applies to headline-style headings; a description containing an entity-name `<h1>` is correct, see 3.8. |
| **Snippet source** | `<main>` carries at least one full sentence about the page. This is what an engine falls back to when it rejects the description, and a page whose only prose is the footer gets the footer printed as its snippet. Boilerplate that repeats sitewide (footer, nav, cookie line) wears `data-nosnippet`. |
| **Canonical** | Absolute, self-referential, matches the served URL incl. trailing-slash convention. |
| **Overview citation** | For a branded query, the page an AI Overview cites is the one carrying a defining sentence in `<main>`. Check the page you want cited actually contains one, opening with the product name. |
| **Open Graph** | `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image` (+`:width`/`:height`). Image is an **absolute** URL, 1200×630. |
| **Card crop safety** | The identity survives a **630×630** crop of the OG image. Google Search ignores the 1.91:1 card and squares it for its result thumbnail; a wide, left-aligned composition loses its wordmark. Crop and look, see 3.2a. Skip for cards generated by cover-cropping a photo; this bites hand-designed cards. |
| **Twitter** | `twitter:card=summary_large_image`, title, description, image. |
| **Sitemap** | Lists all indexable URLs, each with `<lastmod>`; uses an index file if paginated. |
| **robots.txt** | Allows crawling; points at the sitemap. |
| **IndexNow** | Key file at the web root + a post-deploy ping to `api.indexnow.org` (multi-engine: Bing, Yandex, Seznam, Naver). |
| **JSON-LD** | Valid schema.org graph: a stable entity (Person/Organization) + a per-page node, cross-referenced by `@id`. |
| **Breadcrumbs** | `BreadcrumbList` on inner pages (the one rich-result-eligible item here). |
| **`lang`** | `<html lang="…">` set. |
| **Headings/alt** | One `<h1>`/page; informative images have alt. (Defer deep a11y to `/a11y-audit`.) |

---

## Phase 2 — Prioritise

Present findings as a table before fixing. Suggested impact order:

| Priority | Area | Why |
|---|---|---|
| **High** | Titles | A ranking factor and the click-through line. The biggest lever. |
| **High** | Meta descriptions | Not a ranking factor. They decide the snippet and the click, but only when the engine keeps them. |
| **High** | Snippet source | Decides what gets printed when the description is rejected. A landing page with no prose is the common case. |
| **Medium** | Overview citation | Decides which URL an AI Overview links. Same root cause as snippet source, and no tag can fix it. |
| **High** | Canonicals (+ origin/base config) | Prevents duplicate-content ambiguity; unlocks the sitemap. |
| **High** | Open Graph / Twitter | Shared links render a card, not a blank box. |
| **Medium** | Card crop safety | Google squares the OG image for its result thumbnail. Costs a type-size tweak, and the thumbnail is what most people actually see. |
| **Medium** | Sitemap + robots.txt | Helps engines discover and crawl all pages. |
| **Medium** | JSON-LD | Helps engines model the site as an entity. |
| **Low/Win** | BreadcrumbList | The only schema here yielding a *visible* rich result. |
| **Low/Win** | IndexNow | Multi-engine instant re-crawl (Bing/Yandex/…): one key file + a post-deploy ping. |

Dependency: **canonicals and the sitemap need the production origin
configured first.** Ask before proceeding to Phase 3.

---

## Phase 3 — Fix (one area at a time)

For each area: state what changes and why, make the smallest change, then
verify in the rendered HTML.

### 3.0 Pick the injection mechanism

The **markup to produce is identical everywhere** (sections 3.1–3.6). What
differs is where per-page values come from. Map the detected stack:

| Stack | Shared head lives in | Per-page values via |
|---|---|---|
| Static HTML | each file's `<head>` (or introduce an include) | edit each file / templating tool |
| PHP | `inc/head.php` (or similar include) | `$variables` set before the include |
| Astro | `src/layouts/*.astro` | component `Props` + `Astro.site` / `getImage()` |
| Next.js | root layout / `generateMetadata` | the Metadata API export |
| Nuxt | `app.vue` / `useHead()` | `useHead`/`useSeoMeta` per page |
| Hugo / Eleventy / Jekyll | base template partial | front-matter fields + site config |
| WordPress | theme `header.php` or an SEO plugin | the loop / plugin fields |

Centralise in the shared head; vary by per-page value. Resist per-page
`<head>` blocks unless the stack has no shared layout.

### 3.1 Title + description + canonical (target markup)

```html
<title>Page Title - Brand</title>
<meta name="description" content="Unique, specific, ~150 chars." />
<link rel="canonical" href="https://example.com/this-page/" />
```

Build the canonical as `origin + current path`, honouring the site's
trailing-slash convention. Set the production origin in the stack's site
config where one exists (`site` in Astro, `metadataBase` in Next, `baseURL`
in Hugo, `url` in Jekyll, `$basepath` in PHP).

### 3.2 Open Graph + Twitter (target markup)

```html
<meta property="og:type" content="website" />
<meta property="og:site_name" content="Brand" />
<meta property="og:title" content="Page Title - Brand" />
<meta property="og:description" content="Same as meta description." />
<meta property="og:url" content="https://example.com/this-page/" />
<meta property="og:image" content="https://example.com/og/this-page.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="Page Title - Brand" />
<meta name="twitter:description" content="Same as meta description." />
<meta name="twitter:image" content="https://example.com/og/this-page.jpg" />
```

**OG image must be an absolute URL, 1200×630.** Generate it from a
representative page image:

- **Build-time pipeline (Astro/Next/etc.):** use the framework's image API
  (e.g. Astro `getImage({ width:1200, height:630, fit:'cover' })`) and
  prefix the result with the origin.
- **No pipeline:** crop one with a detected CLI tool (see `/img-optimise`):

```python
# Pillow — cover-crop to 1200×630
from PIL import Image, ImageOps
img = Image.open("hero.jpg").convert("RGB")
ImageOps.fit(img, (1200, 630), Image.LANCZOS).save("og/this-page.jpg",
    "JPEG", quality=82, optimize=True)
```
```bash
# ImageMagick equivalent
magick hero.jpg -resize 1200x630^ -gravity center -extent 1200x630 \
  -quality 82 og/this-page.jpg
```

#### 3.2a The square-crop constraint (check this on any hand-designed card)

**Google Search does not render the Open Graph card.** OGP is a social
convention, and 1.91:1 is what its consumers want: Facebook, LinkedIn, Slack,
X, iMessage. Google Search is not one of them. It selects a result thumbnail
on its own heuristics, with `og:image` as one candidate among the page's
images and structured data, then fits it to the result layout's slot. The
standard blue-link thumbnail slot is **square**, so a 1200×630 source loses
about 47% of its width to a crop.

**No Open Graph field can decline that crop.** `og:image:width` and
`og:image:height` describe the file to OGP consumers and say nothing to
Google. The fix is in the artwork, never in the markup.

**So a card has a safe area, and it is 630×630.** Whatever must survive (the
wordmark, the product name, the one line that carries the identity) has to sit
inside it.

**Which square, is not documented.** Observed on dubdigger.com, 2026-09-02:
Google took the **left** 630×630, pixel-identical to a plain left crop, on a
left-aligned composition. That is consistent with a saliency crop following
the ink and equally with plain left-anchoring, and Google publishes neither.
Working rule: **assume the crop lands where the ink is.** Keep the critical
mark within 630px of the composition's own leading edge, and it survives a
left crop; centre the composition and it survives a centre crop.

**One file cannot serve both aspects well, so do not try.** Content narrow
enough to survive *any* square crop sits in the ~345px where the left and
centre squares overlap, and looks lost at 1.91:1, which is the ratio the
social platforms actually use. Fix the specific failure instead. On the
observed case a 12% reduction of the wordmark moved its right edge from
x=675 to x=603, bought the square back, and cost nothing visible in the
wide view.

**Verify by cropping, not by eye.** Two commands, then look at both:

```bash
magick og.jpg -gravity west   -crop 630x630+0+0 +repage /tmp/og-left.png
magick og.jpg -gravity center -crop 630x630+0+0 +repage /tmp/og-center.png
```

And measure the mark rather than guessing at the type size. This prints the
rightmost pixel of the brightest element, which is usually the wordmark:

```python
from PIL import Image
im = Image.open("og.png").convert("RGB"); px = im.load(); W, H = im.size
xs = [x for y in range(H) for x in range(W) if min(px[x, y]) > 240]
print(max(xs))   # must clear 630 with margin to spare
```

**Two things not to reach for.** JSON-LD `image` looks like the lever and is
not: Google uses structured-data images for rich results, and `WebPage` and
`WebSite` are not thumbnail-bearing rich-result types, so it is a hint worth
adding and not a fix worth promising. And `max-image-preview:large` governs
preview *size* permission, not aspect ratio.

**Replacing the image at the same URL does not force a re-crawl.** Nothing
invalidates, so expect the old thumbnail to persist for weeks. If it has to
update now, change the filename so it reads as a new asset. IndexNow (3.7)
pings page URLs, not assets, so it does not help here.

### 3.3 Sitemap

- **Has a sitemap plugin/integration** (Astro `@astrojs/sitemap`, Next
  `sitemap.ts`, Hugo built-in, Jekyll `jekyll-sitemap`): enable it; it
  reads the configured origin.
- **No plugin:** generate `sitemap.xml` from the page list, each URL with a
  `<lastmod>`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://example.com/</loc><lastmod>2025-01-15</lastmod></url>
  <url><loc>https://example.com/about/</loc><lastmod>2025-01-15</lastmod></url>
</urlset>
```

`lastmod` helps engines prioritise re-crawl — but **only if accurate**; a
stale date can suppress re-crawling. Source it per page from
`git log -1 --format=%cs -- <file>`, or, when shared layouts/includes mean
any change re-renders every page, use a single site-wide date (the last
build/commit) for all URLs. Regenerate it on each build/deploy so it never
goes stale.

### 3.4 robots.txt

Place at the web root (`public/`, `static/`, or site root):

```text
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap-index.xml
```

(Point at `sitemap-index.xml` if the generator produces an index, else
`sitemap.xml`.)

### 3.5 JSON-LD structured data (target markup)

One `@graph`: a stable entity referenced by `@id`, plus a page node whose
`@type` matches the page role (`WebSite` home, `CollectionPage` hub,
`ImageGallery`/`Article`/`Product`… leaf). Inject as a raw script in the
head — escape nothing the framework would reprocess (Astro: `is:inline`):

```html
<script type="application/ld+json">
{ "@context":"https://schema.org","@graph":[
  {"@type":"Person","@id":"https://example.com/#person","name":"…"},
  {"@type":"ImageGallery","@id":"https://example.com/page/#page",
   "url":"https://example.com/page/","name":"…","description":"…",
   "image":"https://example.com/og/page.jpg",
   "author":{"@id":"https://example.com/#person"}}
]}
</script>
```

### 3.6 BreadcrumbList (target markup)

Use explicit labels per page (cleaner than slug-derived). Home gets none:

```json
{"@type":"BreadcrumbList","itemListElement":[
  {"@type":"ListItem","position":1,"name":"Home","item":"https://example.com/"},
  {"@type":"ListItem","position":2,"name":"Section","item":"https://example.com/section/"},
  {"@type":"ListItem","position":3,"name":"This Page","item":"https://example.com/section/this/"}
]}
```

Fold it into the same `@graph` as 3.5.

### 3.7 IndexNow (multi-engine instant indexing)

A keyed ping that tells **Bing, Yandex, Seznam and Naver** to re-crawl
specific URLs immediately, instead of waiting for a scheduled crawl.
Stack-neutral: a static key file plus an HTTP POST. Three parts:

1. **Generate a key** (any 8–128 hex chars):
   ```bash
   openssl rand -hex 16
   ```
2. **Host the key file** at the web root so ownership verifies — a file
   named `{key}.txt` containing exactly the key. Same asset location as
   robots.txt (3.4): `public/`, `static/`, or the site root.
   ```bash
   printf '%s' "$KEY" > <web-root>/$KEY.txt
   ```
3. **Ping after deploy** — POST the URL list (reuse the sitemap's page
   list) to the aggregator, which fans out to every participating engine:
   ```bash
   curl -fsS -X POST "https://api.indexnow.org/indexnow" \
     -H "Content-Type: application/json; charset=utf-8" \
     -d '{"host":"example.com","key":"'"$KEY"'",
          "keyLocation":"https://example.com/'"$KEY"'.txt",
          "urlList":["https://example.com/","https://example.com/about/"]}'
   ```

Wire the ping to fire **after** content is live (the key file must be
reachable first) via whatever the stack uses to ship:

| Stack / deploy | Where the ping lives |
|---|---|
| Manual / FTP (static, LAMP, PHP) | a standalone `indexnow.sh` the user runs post-upload |
| Build + deploy script | a post-deploy step in that script |
| Host deploy hooks (Netlify/Vercel/Cloudflare) | a deploy-success webhook or function |
| Node/JS projects | a `postdeploy` npm script (`node indexnow.mjs`) |

Use `api.indexnow.org` (distributes to all engines), **not** a
single-engine endpoint. Submit the full URL list each time — it's cheap and
idempotent. **Don't** ping during the skill run (content isn't live yet) —
it belongs in the Phase 5 checklist.

---

### 3.8 Snippet source (what gets printed when the description is rejected)

A description is a request, not an instruction. An engine that judges it
unhelpful — most often because it restates the `<h1>`, or is too short to say
anything — writes its own from the page's prose. So audit two things beyond
the tag itself.

**Read the description against the `<h1>` on the same page.** If the
description opens with the heading verbatim, it is a duplicate wearing a
different tag. Rewrite it to say what the page *does*, and let the heading keep
the slogan:

```html
<!-- h1: "Dig the Extended Scene. Dub Techno First." -->
<meta name="description" content="Dig the Extended Scene. Dub Techno First. A map of scenes." /> <!-- discarded -->
<meta name="description" content="Type an artist, see who they worked with and what labels they released on." /> <!-- kept -->
```

**Only where the `<h1>` is a headline.** On a leaf page the heading is normally
the thing's own name — a product, an artist, an article title — and every good
description will contain it. Naming the entity and then saying something new is
right, not a duplicate:

```html
<!-- h1: "DeepChord" -->
<meta name="description" content="DeepChord on Dub Digger: 247 releases, 21 labels and 48 collaborators." /> <!-- fine -->
```

The failure is a description whose *whole content* is the heading again. So a
name of a word or two being contained in the description is expected; a
heading that is a sentence or a slogan, appearing at the front of the
description, is the duplicate. Substring containment alone will flag every leaf
page on the site, so judge it, do not grep it.

**Then count the prose in `<main>`.** Landing pages fail this constantly: a
headline, a form and three stat figures is not a sentence, so the only prose in
the document is the footer, and the footer is what gets published as the
snippet. Strip the tags and look at what is left:

```bash
curl -s <url> | python3 -c "
import sys, re
h = sys.stdin.read()
m = re.search(r'<main[^>]*>(.*?)</main>', h, re.S)
t = re.sub(r'<[^>]+>', ' ', re.sub(r'<script.*?</script>', '', m.group(1), flags=re.S))
t = re.sub(r'\s+', ' ', t).strip()
print(t); print(); print('words:', len(t.split()))
"
```

Under ~40 words with no full sentence means there is nothing to fall back to.
Either add a sentence of real copy, or accept the description as the only
answer and make it good.

**Mark sitewide boilerplate either way.** A footer or a cookie line is the same
text on every page, so it can never describe any one of them:

```html
<div data-nosnippet> … footer … </div>
```

Google reads `data-nosnippet` on `span`, `div` and `section` only, so put it on
one of those rather than on `<footer>` or `<nav>`. It suppresses the text as a
snippet source and nothing else: the content is still indexed and the links are
still followed.

---

### 3.9 Overview citations (which URL gets linked)

The sibling of 3.8, and a different failure. 3.8 is about *what text* an engine
prints. This is about *which page* it links when it answers a question about the
site as a whole.

An AI Overview grounds its answer in retrieved passages and cites the URL each
passage came from. It quotes rendered body text. A meta description is not a
candidate, and neither is JSON-LD — so nothing in 3.1 or 3.5 can move this. The
lever is prose, and only prose.

**The symptom is an accurate Overview pointing at the wrong page.** Typically
`/about` or `/info` for a branded query, because that is the only page carrying
a sentence of the form *"X is a …"*. A home page made of a headline, a form and
three figures cannot be cited for a definition it does not contain. It is not
losing the comparison; it was never a candidate.

**Test it by asking which page defines the thing:**

```bash
# The prose counter from 3.8, run against the page you WANT cited, then against
# the page currently being cited. Then look for a defining sentence in each.
curl -s <url> | grep -oiE "[^.>]*\b<product name> (is|was) an? [^.<]*\." | head
```

No match on the page you want cited is the whole diagnosis.

**The fix is a defining sentence in `<main>`, opening with the name.** That is
the shape retrieval matches for a branded "what is this" query. Two things it
does *not* require, both of which people assume:

- **It need not be above the fold.** Retrieval does not weight hero position
  the way a designer does. A short block after the main content is enough, and
  it leaves a deliberately spare first screen alone. That matters, because the
  reason these pages have no prose is usually a design decision worth keeping.
- **It need not be long.** Two or three sentences that say what the thing is and
  who it is for will do.

**Say what it buys, honestly.** It makes the page *eligible*. It does not
guarantee the citation moves, because a dedicated About page still has more
depth on the same subject and may keep winning. What is certain is the current
state: a page with no prose cannot be cited for a prose answer.

**Do not weaken the page currently being cited** to help another one win. That
trades a good page for a citation. And check whether the citation is worth
moving at all: if the site's header carries its search and navigation on every
page, a visitor landing on `/about` is not lost, and this may be a finding to
report rather than fix.

---

### 3.10 Templated titles and descriptions (data-driven pages)

The pages that matter most by count are usually built from one template: a
product, an artist, a record, a place. Each template is one string that
renders thousands of times, so review it the way you review code. Read the
logic, render real rows through it, and check the edge cases.

**Know which tag does what before adding to either.** The title is a ranking
factor. The description is not, and Google has said so for years: it only
decides the snippet and the click, and only when the engine decides to keep
it. So a figure, a feature or a keyword in a description buys no rank. Put it
there only if it tells a searcher something the title does not.

**A description that restates the title gets thrown away, like one that
restates the `<h1>` (3.8).** `King Tubby, Artist page on Brand` repeats the
title word for word, and across 200,000 pages it is also near-duplicate
boilerplate. The engine drops it and writes its own snippet from whatever the
page has. Keep one fact the title cannot hold:

| Page kind | The fact to keep | Example |
|---|---|---|
| Hub (artist, label, category) | What is behind it, in counts | `Echocord on Brand: 79 artists and 246 releases.` |
| Leaf item (record, product) | What the object itself says: who, where, when | `C.C.C.D, release by Sweet Exorcist, released on Warp Records in 1991.` |

**Cut the tail every page shares.** `…, from the Discogs credit dumps.` was
on every page, so it told nobody anything and made every description longer.
A part that stays the same across the whole template is a candidate to cut
before anything else is.

**Order facts the way the page orders them.** If the tabs run Releases,
Labels, Collaborators, the counts do too. When the page's tabs change, the
description's order is one of the places that goes stale.

**Do not make the snippet about what is missing.** A fallback like `X is in
this database, but no credits are recorded for it.` puts the page's weakest
fact in the one line a searcher reads, often on pages that do hold other
things. Say what is there, or just the name and the brand. Honest absence
belongs on the page itself.

**Build the sentence from parts, not by concatenation.** Fields that can be
missing make a template read wrong in ways that only show up in the output.
`C.C.C.D by Sweet Exorcist, 1991 on Brand: 6 credits` reads as though the
record came out on Brand. Give each fragment its own preposition, drop it
whole when its field is empty, then join:

```ts
const released = [label && `on ${label}`, year && `in ${year}`].filter(Boolean).join(" ");
const description = [title, by && `release by ${by}`, released && `released ${released}`]
  .filter(Boolean).join(", ").concat(".");
```

**Leaf titles: add what people type, and what tells two pages apart.**

- **The parent.** Search for a record and people type the artist and the title
  together. Many item names are generic on their own ("Untitled", "EP",
  "Remixes"), so `Title by Artist — Brand`. Use the first name only when there
  can be several: a title is a name, not a credit line.
- **The kind, when types can collide.** When an artist, a label and a record
  can all be called "Chain Reaction", `Chain Reaction — Brand` is the same
  title on different pages. `Chain Reaction (label) — Brand`, in the same
  wording the page itself uses for the kind.
- **A search results page names its query**: `Search for “pole” — Brand`.
  Even when `robots.txt` blocks these pages, the title is what a browser tab and
  its history show, and the home title on every query page makes them all look
  the same.
- **The home title uses the site's own words.** An internal word ("index",
  "platform", "hub") that neither the site nor a searcher uses is a wasted slot.
  Take the phrase the site already uses to describe itself.

**Check descriptions against what the page does now, not what it did when
they were written.** A description that says "ranked by X" after the list
started opening in another order is a false claim in the snippet. It passes
every grep and only shows up when someone reads it next to the page.

---

## Phase 4 — Verify

Inspect the **rendered HTML**, not just source — a missing origin/base
config or a templating typo only shows there. Build first if the stack has
a build step, else open the served file:

```bash
# whichever applies: npm run build / hugo / jekyll build / (none)
grep -E 'canonical|name="description"|og:|twitter:|ld\+json' <output>/index.html
cat <output>/sitemap*.xml          # all URLs present?
sips -g pixelWidth -g pixelHeight <output>/og/<file>.jpg  # 1200×630?
```

For templated pages (3.10), render real rows through the template, edge
cases included: a missing field, a zero count, a name two entity types share.
Print the pair side by side and read them as a searcher would:

```bash
for u in / "/?q=test" /artist/1 /label/1 /release/1 /release/<one-with-no-year>; do
  echo "== $u"
  curl -s "localhost:4321$u" | grep -oE '<title>[^<]*</title>|name="description" content="[^"]*"'
done
```

Then read the description against the `<h1>` of the same file, and check the
key landing pages carry a sentence of prose (3.8). Both are judgement calls a
grep cannot make: the tag being present is not the same as it being used.

```bash
grep -E '<h1|name="description"|data-nosnippet' <output>/index.html
```

---

## Phase 5 — Summary & deploy checklist

Output a status table (area | status | notes), then the steps that live
**outside** the codebase:

1. **Deploy the built output** — none of this is live until the new build
   ships (incl. sitemap + robots.txt + the IndexNow key file).
2. **Submit the sitemap index** (not a paginated child like
   `sitemap-0.xml`) in **Google Search Console** and **Bing Webmaster
   Tools** (Bing can one-click *import from GSC*, which also verifies it).
3. **Ping IndexNow** (3.7) once the deploy is live, so Bing/Yandex re-crawl
   on demand. Re-run it after every future deploy (an alias/`postdeploy`
   hook keeps it one step).
4. **Validate:**
   - `validator.schema.org` — confirms *all* JSON-LD, including
     non-rich-result types (Person, WebSite, ImageGallery…).
   - Rich Results Test — only detects rich-result-eligible types
     (BreadcrumbList, Article, Product…). "No items detected" for a
     Person/WebSite/Gallery page is **expected, not a bug**.
   - `opengraph.xyz` or a private chat paste — confirms the OG card.
   - **Square-crop the OG image yourself** (3.2a). No validator checks
     this, and `opengraph.xyz` shows the 1.91:1 view that always looks
     right.
5. **Patience note:** rich results only appear in live search after a
   re-crawl; the test tools confirm correctness immediately.

---

## Notes

- **Voice for prose:** titles and descriptions are published copy. Read the
  page before writing its description; keep the author's voice; make it
  specific to that page; avoid em-dashes in the description. The separator
  between a title and its brand (`Page — Brand`, `Page | Brand`) is title
  convention, not prose, and a rule against dashes in copy does not apply to it.
  Where the page already has a lead sentence the author wrote, start from it:
  it is their voice, and it is already true.
- **How to present a review:** one table per page kind, with the logic in
  words, a real rendered example, and the proposal, then say which changes are
  fixes (wrong, stale, ungrammatical) and which are judgement calls. When the
  author sends replacement copy, apply it word for word and fix only typos.
- **A changed string has other copies.** Descriptions and titles get quoted in
  project docs, code comments and style guides. Grep the old string across the
  repo after changing it, and update what describes it.
- **Report what you notice on the way.** Reading every page's copy turns up
  prose problems outside the tags (a claim the site has since dropped on one
  page but not another). Flag them as out of scope and let the author decide.
- **One head, many values:** centralise in the shared layout/partial and
  vary by per-page value. Only fall back to per-file `<head>` edits when
  there is genuinely no shared template.
- **Identical markup, different mechanism:** when in doubt, write the exact
  tags from Phase 3 and wire the per-page values through whatever
  templating the detected stack uses.
- Related: `/a11y-audit` (headings, alt, lang), `/img-optimise` (the source
  images OG cards are generated from, and the tool-detection pattern).
