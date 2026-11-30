# Refocus rebuild: Sanity schema proposal

Status: **proposal for review**. No page templates are written until this is approved.

Stack: Next.js (App Router, RSC) + Sanity (embedded Studio at `/studio`) + Tailwind, on Vercel.

---

## 1. Inventory (re-crawled 29 Nov 2026 from https://refocus-hub.vercel.app, following every internal link from `/`)

26 pages, all `200`, all carrying `noindex, nofollow`. `/sitemap/` is not linked from anywhere; in the new build it becomes a generated route, not an editable document.

| Template | # | Pages (current URL) |
|---|---|---|
| Home | 1 | `/` |
| Hub | 4 | `/diagnosis-main-page/` · `/neuroscience-main-page/` · `/care-main-page/` · `/learning-page/` |
| Service | 11 | `/diagnosis-main-page/child-adolescent-adhd/` · `…/child-adolescent-autism-asd/` · `…/combined-adhd-asd/` · `…/child-adolescent-psychiatric/` · `/adult-adhd-assessment/` · `/adult-autism-assessment/` · `/care-main-page/adhd-assessments-for-women-approaching-perimenopause/` · `/neuroscience-main-page/qeeg-brain-mapping/` · `…/exomind/` · `…/neurofeedback/` · `…/photobiomodulation/` |
| Prices | 1 | `/prices/` |
| Standard page | 7 | `/about-us/` · `/contact/` · `/free-consultation/` · `/at-home-brain-therapy-2/` · `/neurohormone-clinic/` · `/care-main-page/adhd-medication-treatment-pathway/` · `/care-main-page/hrt-treatment-pathway/` |
| Blog index | 1 | `/neuro-blog/` |
| Blog post | 1 | `/can-hormone-therapy-improve-neurodivergent-symptoms/` |

Hidden from menu and site map today (pages still live): `/care-main-page/`, `/neurohormone-clinic/`, `/care-main-page/hrt-treatment-pathway/`.

### Routing: the brief's routes don't match 7 live URLs

| Brief says | Live reality |
|---|---|
| `service` at `/[hub]/[slug]/` | `/adult-adhd-assessment/` and `/adult-autism-assessment/` are at the **root**; the women's ADHD assessment (a diagnosis service) sits under **`/care-main-page/`** |
| `page` at `/[slug]/` | ADHD medication and HRT pathways are **`/care-main-page/<slug>/`** |
| `hub` at `/[hub]/` | ✓ (hubs are root-level) |

**Proposal:** decouple *URL parent* from *category*. Every routable document gets `slug` + optional `parent` (reference to a `hub`). The path is `/{parent.slug}/{slug}/`, or `/{slug}/` when `parent` is empty. A `service` keeps a separate `hub` field for grouping (breadcrumbs, service grids, menu) that does not affect its URL.

One catch-all route `app/(site)/[...path]/page.tsx` resolves the path against **hub | service | page | post** in a single GROQ query and calls `notFound()` if nothing matches. This is the "query both types, 404 if neither" rule from the brief, extended to all four. A custom validation rule rejects two documents with the same computed path. The home page is the `page` with slug `home`, served at `/`. All 26 URLs stay identical (no redirects needed).

---

## 2. Document types

### `siteSettings` (singleton)
| Field | Type | Notes |
|---|---|---|
| `siteName` | string | "Refocus The Brain Hub" |
| `logo`, `logoOnDark` | image | header variants (scrolled / over hero) |
| `phone` | string | display "0161 470 7093" |
| `phoneE164` | string | `+441614707093` for `tel:` |
| `whatsapp` | string? | |
| `email` | string | |
| `address` | object | street, locality, postcode, country, `geo {lat,lng}`, `mapEmbedUrl`, `googleBusinessUrl` |
| `openingHours` | array of `{days, opens, closes}` | also feeds JSON-LD `openingHoursSpecification` |
| `bookingCta` | `link` | "Book a free 15-min call" → `/free-consultation/` |
| `mainNav` | array of `navItem` | see objects |
| `footerColumns` | array of `{title, links: link[]}` | |
| `socialLinks` | array of `{platform, url}` | |
| `regulators` | array of `{name, logo, url}` | the "registered and recognised by" strip |
| `medicalDisclaimer` | Portable Text (basic) | footer |
| `googleRating` | `{ratingValue, reviewCount, profileUrl}` | aggregate shown in testimonial headers |
| `organization` | object | legalName, foundingDate, sameAs[], medicalSpecialty[], priceRange (feeds JSON-LD) |
| `defaultSeo` | `seo` | fallback title template, description, OG image |

### `hub`
| Field | Type |
|---|---|
| `title` | string (internal + breadcrumb label) |
| `slug` | slug, required |
| `parent` | reference → `hub` (optional; unused today, all hubs are root) |
| `hidden` | boolean: exclude from menu + site map (Brain care today) |
| `sections` | **page builder** (§4) |
| `seo` | `seo` |

### `service`
| Field | Type | Notes |
|---|---|---|
| `title` | string | |
| `shortTitle` | string | menu / card label, e.g. "Adult ADHD Assessment" |
| `slug` | slug, required | |
| `parent` | reference → `hub` | **URL** parent; empty = root |
| `hub` | reference → `hub`, required | **category** for grids, breadcrumbs |
| `audience` | string list: children · adults · women · all | filters on hub grids |
| `cardImage` | image (+alt) | used by `serviceGridSection` |
| `cardSummary` | text | |
| `cardFeatures` | string[] | "Key features include" chips |
| `fromPriceNote` | string | "Assessments from £890, no GP referral required" |
| `prices` | references → `priceItem` | single source for price boxes + prices page |
| `clinicians` | references → `person` | |
| `hidden` | boolean | |
| `sections` | page builder | |
| `seo` | `seo` | |

### `page`
| Field | Type |
|---|---|
| `title`, `slug` (`home` = `/`), `parent` (→ hub, optional), `hidden` | |
| `sections` | page builder |
| `seo` | `seo` |

### `post` (template only, no content migrated yet)
| Field | Type | Notes |
|---|---|---|
| `title` | string, required | |
| `slug` | slug, required | root-level URL |
| `excerpt` | text (≤ 300) | cards + meta fallback |
| `coverImage` | image (+alt), required | hero + card + OG |
| `category` | reference → `category` | blog filter chips |
| `author` | reference → `person` | fallback: organisation |
| `reviewedBy` | reference → `person`? | optional medical reviewer (E-E-A-T) |
| `publishedAt`, `updatedAt` | datetime | `ar-dates`; JSON-LD |
| `body` | Portable Text (`postBody`) | ToC is **derived from H2s at render**, not stored |
| `related` | references → `post` (max 3) | fallback: latest in same category |
| `promo` | reference → `promo` | sidebar banner (`ar-promo`); falls back to a site default |
| `seo` | `seo` (title, description, OG image) | |

Reading time is computed at render.

### Supporting documents (single source of truth for repeated content)
| Type | Why it's a document, not inline | Fields |
|---|---|---|
| `person` | the same 10 staff appear on home, about and 14 service/page team blocks | name, slug, photo (+alt), role, credentialsShort, credentials[], bio (PT), services (→ service[]), group (psychiatry · psychology & neuroscience · practitioners · clinic team), order, showOnHomepage |
| `testimonial` | the same 7 reviews repeat on 13 pages | authorName, avatarColour, rating (1–5), body (text), source (google · other), date, tags (string[] e.g. `neuroscience`, `adhd`), featured |
| `priceItem` | prices appear on `/prices/`, in service price boxes and the blog promo; must never disagree | label, offerPrice, fullPrice?, savingLabel?, note, bookingLink (`link`), group (→ `priceGroup`), order |
| `priceGroup` | prices page sections | title, audience (children · adults · neuroscience · care), image, link (→ service/hub) |
| `category` | blog filter | title, slug |
| `promo` | `ar-promo` banners, reusable | eyebrow, title, body, image, price (→ priceItem), primary/secondary `link` |
| `redirect` | future URL changes without code edits | from, to, permanent |

---

## 3. Shared objects

| Object | Fields |
|---|---|
| `link` | label, type (internal · external · tel · mailto · anchor), internal (→ hub/service/page/post), href, openInNewTab |
| `cta` | `link` + style (primary · ghost · text) |
| `navItem` | label, link, groups[] → `{heading?, links: link[]}`, overviewLink? (dropdown footer link) |
| `imageWithAlt` | Sanity image (hotspot + crop) + `alt` (**required**) + caption? |
| `seo` | title (≤ 60), description (≤ 160), ogImage, noIndex, canonical |
| `sectionBase` (spread into every section) | `eyebrow`, `heading`, `headingLevel` (h2 · h3), `lede`, `anchorId`, `theme` (light · wash · navy · blush), `decoration` (none · waves-left · waves-right · waves-corner), `align` (left · center) |

Portable Text configs:
- **`richText`** (sections): normal, h3, h4, bullet/check/number lists, strong, em, `link` annotation (internal/external), inline image.
- **`postBody`** (blog): adds h2 (drives the ToC), blockquote, and custom blocks `figure`, `callout` (tone: info · warning), `keyTakeaways`, `cardGrid` (inline 2/3-col cards), `ctaBox` (eyebrow, title, body, buttons), `pullQuote`, `table`.

---

## 4. Page builder: `sections: array of [...]`

Each section = `sectionBase` + its own fields. Used by `page`, `hub`, `service`.

### The ten from the brief
| Section | Own fields | Notes / variants |
|---|---|---|
| `heroSection` | h1, sub, image, video? (mp4 + poster), ctas[], points[] (tick list), badge (e.g. Google rating), overlayCard? (image + title + text + link), imagePosition | variant: `fullBleed` (inner pages) · `homeVideo` |
| `richTextSection` | body (`richText`), media? (`imageWithAlt` or collage of 2), mediaSide (left · right), pullQuote? | covers intro/split blocks (`dx-split`, `dx-collage`) |
| `cardGridSection` | cards[] → `{icon?, image?, title, body, link?, featured?}`, columns (2 · 3 · 4), style (plain · icon · image · overlay) | `diff-cards`, `dx-feat`, `dx-tools`, `nc-stage` |
| `serviceGridSection` | groups[] → `{label, eyebrow?, services: → service[]}`, style (cards · compact · overlay) | home services, hub grids (`dx-svc`) |
| `accordionSection` | items[] → `{question, answer: richText}`, aside? (contact card), **emitFaqSchema** (default true) | FAQPage JSON-LD |
| `iconListSection` | items[] → `{icon, title, body?}`, layout (list · chips · grid · values-strip) | `check-list`, `dx-chips`, promise strip |
| `processSection` | steps[] → `{label?, title, body: richText}`, layout (timeline · accordion · numbered), image? | `dx-steps` (expandable), `dx-timeline`, booking steps |
| `testimonialSection` | source (all · byTag · hand-picked), tags[], testimonials (→ testimonial[]), showAggregate (from settings) | `reviews` carousel |
| `pricingSection` | offerBanner? `{tag, text, countdownTo?}`, mode (fullPriceList · priceBox), groups (→ priceGroup[]) **or** items (→ priceItem[]), footnote, ctas[] | `/prices/` page and per-service price boxes, from the same `priceItem` docs |
| `ctaSection` | body, ctas[], image?, phone/email toggles, variant (band · talk · closing) | `closing`, `dx-talk`, `cta_band` |

### Additional sections the crawl shows are needed for "edit every page"
| Section | Own fields | Seen on |
|---|---|---|
| `teamSection` | people (→ person[]) or source (byGroup · showOnHomepage), layout (carousel · grid · compact), filterable | home carousel, about grid, 14 service/page team blocks |
| `contrastSection` | left `{title, items[]}`, right `{title, items[]}`, note | "Why it matters" (without/with) |
| `statementSection` | text, style (belief band · inline statement · pull quote) | `dx-belief`, `dx-statement`, `nc-belief` |
| `calloutSection` | tone (info · important · safety), title, body (richText), aside? `{title, body}` | `dx-info` + `dx-safety`, `nc-safety` |
| `formSection` | form (free-consultation · contact · newsletter · notify), fields config (label, type, required, options[] e.g. "How did you hear about us?"), recipient, successMessage, sideContent (richText + facts[]) | free consultation, contact, notify-me |
| `mapSection` | uses `siteSettings.address`; card title, ctas[] | contact |
| `gallerySection` | images[] (with captions), lightbox: bool | contact clinic photos |
| `productSection` | products[] → `{name, tag, wavelength, views: images[], body, bestFor, price, cta}` | at-home helmets |
| `tableSection` | columns[], rows[] (cells) | at-home comparison table |
| `postFeedSection` | source (latest · category · hand-picked), count, layout (featured + grid · grid), showFilter | blog index, learning hub, related |
| `newsletterSection` | heading, body, image, form copy | blog index, learning hub, posts |
| `logoStripSection` | uses `siteSettings.regulators` (no own fields beyond base) | "registered and recognised by" |
| `videoSection` | video (mp4/Mux url), poster, caption card, points[] | homepage qEEG film |
| `tabsSection` | tabs[] → `{label, image, body, cta}` | homepage "who we help", approach framework |

**24 section types** in total. Every section shares `sectionBase`, so editors set eyebrow/heading/lede/theme the same way everywhere. Variants live in a `variant`/`layout` field rather than as new types, to keep the Studio insert menu manageable (grouped: Content · Services & people · Social proof · Conversion · Media).

---

## 5. JSON-LD (one shared `<JsonLd>` component, driven by the model)

| Schema | Emitted when | Source |
|---|---|---|
| `Organization` + `MedicalClinic` | every page (root layout) | `siteSettings` |
| `WebSite` | home | `siteSettings` |
| `BreadcrumbList` | hub/service/page/post | computed path + titles |
| `FAQPage` | page contains an `accordionSection` with `emitFaqSchema` | its items |
| `MedicalWebPage` / `Service` | service pages | `service` + `priceItem` (offers) |
| `BlogPosting` | post | `post` + `person` |
| `Person` | about page team | `person` |
| `AggregateRating` | only if the client confirms the reviews may be marked up | `siteSettings.googleRating` |

---

## 6. Build rules carried over from the brief (and how each is enforced)

1. **Sanity is the only source of content.** No JSON/MDX content in the repo; the 26 pages are migrated into Sanity by a one-off import script (NDJSON), not kept as fallbacks. If a query returns nothing, the page 404s.
2. **Read client from commit 1:** `createClient({ projectId, dataset, apiVersion, token: SANITY_API_READ_TOKEN, useCdn: false, perspective: 'published' })`. A build-time assertion fails the build if the token is missing, so a private dataset can never silently render empty pages.
3. **All media via Sanity's image pipeline** + `next/image` (`images.remotePatterns: cdn.sanity.io`). `unoptimized` is never set. Videos via Sanity file assets.
4. **JSON-LD** as above, from day one.
5. **SSG + ISR:** `generateStaticParams` over every computed path; `revalidate = 60`; on-demand revalidation via a Sanity webhook → `/api/revalidate` (tag-based). Client components only at the leaves: accordion, mobile nav, carousel, tabs, lightbox, forms, blog filter.
6. **Embedded Studio at `/studio`:** test `next build --turbopack` with the Studio route; fall back to webpack only if it fails, and record why.
7. **Visual parity first:** port `styles.css` / `pages.css` / `about.css` as global CSS, ship with identical rendering, then refactor to Tailwind component by component.
8. **Still no-indexed:** `robots: { index: false, follow: false }` in the root layout metadata + the existing `X-Robots-Tag` header in `vercel.json`. Kept in code, deliberately **not** a CMS toggle, until the owner says launch.

---

## 7. Decisions I need from you before building

1. **Routing:** approve the single catch-all route with `parent` (URL) decoupled from `hub` (category), so all 26 URLs stay unchanged?
2. **Repeated content as documents:** OK to model staff (`person`), reviews (`testimonial`) and prices (`priceItem`) as shared documents rather than inline per page?
3. **Where the app lives:** a new branch in `refocus-hub` that replaces the static site at cutover, or a new repo and Vercel project? (Recommended: new repo + new Vercel project, keeping the static site live until parity is signed off.)
4. **Sanity project:** is there an existing Sanity account/project for the client? I'll need the project ID, a dataset name (suggest `production`) and a read token (saved as a network secret, never in the repo).
5. **Forms:** keep the email-app placeholder, or send submissions somewhere (Sanity document, email service, CRM)?
