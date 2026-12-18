# Google Search Console Setup Guide

## Before starting

This project has no confirmed public domain or deployment. Search Console cannot verify ownership of a local folder or localhost site. Publish the site over HTTPS first, choose one canonical hostname (for example, decide between `www` and non-`www`), and make sure its homepage, `robots.txt` and final sitemap are publicly accessible.

The current workspace `sitemap.xml` is an intentionally empty template because the domain is not known. **Do not submit it.** Populate it with the ten intended indexable URLs and absolute HTTPS URLs after deployment. Exclude the six unpublished `noindex` agency stubs.

## 1. Add and verify a property

1. Sign in at [Google Search Console](https://search.google.com/search-console/) with the Google account that should own the site.
2. Select **Add property**.
3. Prefer a **Domain property** if you control DNS:
   - Enter the bare domain only, such as `<your-domain>`—no protocol, path or `www`.
   - Copy the DNS TXT verification value shown by Search Console.
   - Add that TXT record at the domain's DNS provider. Preserve any existing TXT records.
   - Return to Search Console and select **Verify**. DNS propagation can take time; if it fails, check the exact host/name and value and try again later.
   - Domain properties include protocol and subdomain variants.
4. If DNS access is unavailable, create a **URL-prefix property** with the exact deployed origin, such as `https://<canonical-host>/`, and choose an offered method:
   - **HTML file:** upload the exact verification file to the site root and confirm its specified URL returns successfully. Keep the file in place.
   - **HTML tag:** put the exact Search Console verification meta tag in the homepage `<head>` and keep it there.
   - **Google Analytics or Tag Manager:** use only when the corresponding tag/container is already installed and the signing-in account has the required access. This project has no GA4 or GTM tag installed, so these methods are not currently available.
5. After verification, add other users through Search Console settings with the minimum access they need. Do not remove the only working verification method.

The verification value is account/property-specific. Store the real value supplied by Google in the chosen DNS/hosting configuration; this guide intentionally contains no fabricated token.

## 2. Prepare and submit the sitemap

1. Deploy the finished site at its selected canonical HTTPS host.
2. Populate the root `sitemap.xml` with absolute `<loc>` URLs for only the ten indexable pages listed in the [technical SEO audit](./Technical_SEO_Audit.md). Use the exact canonical URL for each page.
3. Check that the sitemap is valid XML, returns HTTP 200 without authentication, is not blocked by `robots.txt`, and contains no redirects, noindex pages, staging URLs or alternate URL variants.
4. Add this directive to root `robots.txt`, replacing the placeholder with the actual host:

   ```text
   Sitemap: https://<canonical-host>/sitemap.xml
   ```

5. In Search Console, select the verified property, open **Sitemaps**, enter `sitemap.xml` (or its full URL if requested), then submit.
6. Review the Sitemaps report for fetch/parse status and discovered URLs. A successful sitemap submission is not a guarantee that every URL will be crawled or indexed.

For this small site, a sitemap is useful for discovery but is not a substitute for crawlable internal links. The current XML template has zero URLs and is not ready to submit.

## 3. Check crawl and search performance

- In **URL inspection**, test the deployed homepage and a representative Lenovo guide. Review the indexed result and live test separately; use **Request indexing** only after the page is public, canonical, useful and ready.
- In **Page indexing**, investigate excluded and error URLs. A local `index,follow` directive is not evidence that Google crawled or indexed the deployed URL.
- In **Performance → Search results**, compare date ranges and inspect clicks, impressions, CTR and average position by query, page, country and device.
- Use the `India` country filter for India-focused analysis. Record the date range and filters with each export.
- Data may take several days to appear. Do not report index status without Search Console evidence for the actual property.

## Official references

- [Verify your site ownership](https://support.google.com/webmasters/answer/9008080?hl=en)
- [Sitemaps report and submission](https://support.google.com/webmasters/answer/7451001?hl=en)
- [Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [URL Inspection tool](https://support.google.com/webmasters/answer/9012289?hl=en)
