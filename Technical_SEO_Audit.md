# Technical SEO Audit — RankBoost Digital / Lenovo Demonstration

**Audit date:** December 18, 2026  
**Audit scope:** Static files in this workspace; no production host or hosting provider is configured.

## Executive summary

The site now has root-level crawler files, explicit robots directives, clean directory-style URLs for the ten intended indexable pages, and structured data where it is supportable. Six empty legacy agency placeholders were replaced with truthful noindex stubs so they do not present blank/thin pages as search landing pages. The Lenovo demonstration remains separate from the RankBoost Digital agency homepage.

**Deployment blockers:** The public origin and hosting platform are unknown. Therefore `robots.txt` does not yet include a `Sitemap:` URL, `sitemap.xml` is a valid but empty deployment template, and root-relative canonical/structured-data URLs must be converted to absolute HTTPS URLs after the domain is selected. Production HTTPS redirects, status codes, crawl access, Search Console indexing, Core Web Vitals and real-device mobile behavior cannot be verified from these local files.

## Findings and implementation

| Area | Finding / change | Status |
|---|---|---|
| `robots.txt` | Added root `robots.txt` allowing crawl. Sitemap directive is withheld until a real origin exists; the file says why. | Implemented; add Sitemap URL before launch |
| XML sitemap | Added root `sitemap.xml`, valid XML with the standard sitemap namespace. It intentionally contains no URLs until the production origin is known. | Template only; do not submit while empty |
| Canonical tags | Root-relative self-canonicals exist on all 16 HTML documents. This resolves against the eventual host but is not yet a production-verified canonical strategy. | Convert to absolute HTTPS URLs and verify after domain selection |
| Meta robots | Ten intended public pages declare `index,follow,max-image-preview:large`; six legacy placeholder routes declare `noindex,follow`. | Implemented |
| Clean URLs | Nine Lenovo pages use directory URLs backed by `index.html`; agency homepage is `/`. | Implemented in files; hosting must support directory index documents |
| Redirects | No duplicate live URLs or hosting provider are configured. No speculative Apache/Netlify/Vercel redirect rules were added. | Configure HTTPS, host and trailing-slash redirects at the chosen host |
| Internal links | Local links were checked against files and directory index documents. | Passed in local check |
| External links | Official Lenovo destinations use HTTPS. Five current destinations returned HTTP 200 when checked; series links were adjusted to their resolved destination URLs. | Passed destination check; recheck after launch |
| Duplicate metadata | HTML title and description uniqueness checked across the site pages, including noindex stubs. | Passed in local check |
| Images | One generic inline SVG illustration is shared across case-study guides (650 bytes); no raster image is present. | Already lightweight |
| Image loading | The illustration is in the hero/initial viewport; it is not lazy-loaded to avoid delaying likely LCP content. Added asynchronous decode and high fetch priority. | Implemented |
| CSS/JavaScript | Local stylesheet is about 9 KB; local script is about 425 bytes and deferred. No third-party scripts or external fonts are loaded. | Lightweight; no build/minifier needed |
| Font loading | System font stack; no remote font requests or font blocking. | Implemented |
| Mobile/accessibility | Existing mobile/tablet layouts, keyboard focus treatment, skip links, semantic landmarks and reduced-motion handling are present. | Static checks passed; device testing remains |
| Structured data | Organization on the agency home; Article and BreadcrumbList on guide pages; BreadcrumbList on the case-study hub. | JSON syntax validated; absolute URLs need production origin |
| Product schema | No Product/Offer markup added: pages contain no verified individual product offers, current prices or complete product details. | Correctly omitted |
| Crawl/index status | Local HTML includes index directives for ten intended public pages; no production HTTP responses or robots fetch available. | Crawl intent configured; not proof of crawl/index |

## Crawl and URL inventory

The intended indexable URLs are:

- `/`
- `/case-studies/lenovo-india/`
- `/case-studies/lenovo-india/ideapad/`
- `/case-studies/lenovo-india/thinkpad/`
- `/case-studies/lenovo-india/yoga/`
- `/case-studies/lenovo-india/gaming/`
- `/case-studies/lenovo-india/students/`
- `/case-studies/lenovo-india/programming/`
- `/case-studies/lenovo-india/under-50000/`
- `/case-studies/lenovo-india/ideapad-vs-thinkpad/`

The former empty agency routes (`about.html`, `blog.html`, `contact.html`, `email-marketing.html`, `seo-service.html`, `website-development.html`) now contain clearly unpublished noindex stubs. They are intentionally excluded from the sitemap. If any becomes a real page, replace the stub, remove `noindex`, add it to internal navigation where appropriate, and update the sitemap.

The obsolete zero-byte `images/robots.txt` and `images/sitemap.xml` placeholders were removed. The root-level crawler files are authoritative.

All six noindex routes still return whatever HTTP status the static host assigns to existing files (typically 200). For a finished production site, prefer a genuine 404 response if these routes are not intended to exist; otherwise publish real content and make an explicit indexation decision.

## Structured data notes

- `Organization` describes only RankBoost Digital, without inventing a logo, address, phone, sameAs profile or production URL.
- Lenovo editorial guides use generic `Article` markup. Dates and images are omitted rather than fabricated.
- Breadcrumb JSON-LD mirrors the visible breadcrumb trail. URL values are root-relative pending a production origin; convert to absolute URLs before launch and validate with Google's Rich Results Test and Schema.org Validator.
- No FAQ rich-result eligibility is claimed. FAQ content remains visible page content.
- No product price/offer schema is emitted.

## Performance and Core Web Vitals

No Lighthouse, PageSpeed Insights, CrUX or field data test was run; therefore **no performance score or Core Web Vitals pass/fail is claimed**. The lightweight static files suggest little client-side work but cannot establish real user performance.

After deployment:

1. Run PageSpeed Insights for the homepage and representative Lenovo pages at `https://pagespeed.web.dev/`.
2. Record separate mobile and desktop Lighthouse lab results, including LCP, INP/TBT diagnostics, CLS, image opportunities and transfer sizes.
3. Check field Core Web Vitals/URL inspection in Search Console when sufficient real-user data is available. Lab results are not field results.
4. Repeat with a representative mobile device/network profile and verify the menu, text reflow, touch targets, contrast and focus visibility.

## Technical SEO launch checklist

- [ ] Choose the canonical production hostname (www or non-www) and hosting base path.
- [ ] Serve the whole site over HTTPS and configure a permanent server/host redirect from HTTP to the chosen HTTPS host.
- [ ] Configure the chosen host's directory-index and trailing-slash behavior; permanently redirect alternate forms to one URL.
- [ ] Replace root-relative canonicals with absolute self-referencing HTTPS URLs on all indexable pages; confirm one canonical per page.
- [ ] Convert root-relative breadcrumb JSON-LD `item` URLs to absolute URLs; validate JSON-LD in Rich Results Test and Schema.org Validator.
- [ ] Populate `sitemap.xml` with only the ten canonical, indexable URLs, using absolute HTTPS `<loc>` URLs.
- [ ] Add `Sitemap: https://<chosen-host>/sitemap.xml` to root `robots.txt` after the host is confirmed.
- [ ] Ensure robots rules do not block HTML, CSS, JS or the illustration; confirm root `robots.txt` returns HTTP 200.
- [ ] Confirm intended pages return 200; obsolete routes return the intended 404/410 or become genuine indexable pages.
- [ ] Test internal and external links on the deployed host; check redirect chains and 404/5xx responses.
- [ ] Submit the final sitemap in Search Console and inspect representative URLs. Report indexation only based on Search Console evidence.
- [ ] Run mobile and desktop PageSpeed Insights/Lighthouse tests; do not substitute a local estimate for measured scores.
- [ ] Run a keyboard/screen-reader and mobile viewport check; resolve any overflow, focus or interaction issues.

## Validation performed locally

- Parsed all 16 HTML files for title, description, canonical and robots elements; found 16 unique titles/descriptions and exactly one H1 per page.
- Counted ten indexable pages and six noindex placeholders.
- Resolved 129 local navigation/asset links against directory-index paths; found zero broken local links.
- Parsed all ten JSON-LD blocks as JSON (`Organization`: 1, `Article`: 8, `BreadcrumbList`: 9); checked root sitemap XML for well-formedness. The sitemap currently has zero URL entries by design.
- Measured local static asset sizes (SVG 650 bytes, CSS 9,236 bytes, JS 425 bytes) and inspected image loading behavior, CSS breakpoints, script loading and font sources.
- Opened the local site in a browser at 390px and 768px widths across all ten intended public pages; no horizontal overflow was observed. Verified the mobile menu changes `aria-expanded` when activated.
- Confirmed root `robots.txt` and `sitemap.xml` are served by the local static server with HTTP 200. Checked five Lenovo external destinations; they returned HTTP 200, and series CTA links now use the resolved URLs.

These checks do not verify production HTTP status, redirects, TLS configuration, production crawlability, Search Console indexing, Core Web Vitals or search performance. No page is claimed to be indexed.
