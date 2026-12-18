# Google Analytics 4 Setup and Event Tracking Guide

## Current project status

No GA4 Measurement ID was supplied, and this workspace contains no GA4 or Google Tag Manager tag. **No analytics tag has been installed and no GA4 data is being collected by this project.** Do not deploy the template token below as if it were a valid ID.

## 1. Create a GA4 property and web stream

1. Sign in to [Google Analytics](https://analytics.google.com/) with the account that should own the property.
2. Create or select an Analytics account and create a GA4 property for RankBoost Digital.
3. Set the reporting time zone to the business reporting zone (India Standard Time if India is the reporting basis) and currency only if relevant. These settings affect reporting and may be difficult or impossible to change for historical data.
4. Add a **Web** data stream for the final deployed canonical HTTPS origin.
5. Copy the real Measurement ID displayed in the stream. It has a `G-...` format. Keep it in the site's deployment configuration; do not commit a real secret or paste a placeholder into production.
6. Choose one installation method:
   - **Google tag (gtag.js):** simple for this small static website if a real ID is supplied and the site's consent requirements are addressed.
   - **Google Tag Manager:** useful when marketing tags and event rules need to be managed without code releases. Install one GTM container only and avoid simultaneously loading duplicate GA4 tags.

## 2. Optional direct-tag template (not active)

The following is a template only. Replace `{{GA4_MEASUREMENT_ID}}` with the actual ID from the GA4 web stream before deployment. Until then, leave this snippet out of the website.

```html
<!-- Template only: do not deploy until the real GA4 Measurement ID is supplied. -->
<script async src="https://www.googletagmanager.com/gtag/js?id={{GA4_MEASUREMENT_ID}}"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() { dataLayer.push(arguments); }
  gtag('js', new Date());
  gtag('config', '{{GA4_MEASUREMENT_ID}}');
</script>
```

For the current static, multi-page site, the standard Google tag collects `page_view` on page loads. Do not also send a second manual page-view event for the same load. If using a consent-management solution, configure Google tags to respect the site's consent requirements before enabling collection.

## 3. Recommended events

| Action | GA4 event | Collection approach | Notes |
|---|---|---|---|
| Page views | `page_view` | Automatically sent by the configured Google tag on page loads. | Check one page load produces one event; do not duplicate it with a second GTM trigger. |
| CTA clicks | `cta_click` (custom) | GTM link-click trigger for the site's `.btn` links, or a code listener after a real ID is installed. | Suggested low-cardinality parameter: `cta_id`; optionally `cta_text` and `link_url`. Distinguish internal guide links from external product-reference links if useful. |
| Contact clicks | `contact_click` (custom) | GTM link-click trigger for `mailto:`, `tel:` or a future published contact route. | The current site has no published contact details/form. Do not send email addresses, phone numbers or full `mailto:` URLs as event parameters. |
| Successful form submissions | `generate_lead` (recommended event) | Fire only after a real form submission succeeds, ideally from a confirmation state or success callback. | There is no live contact form now. Do not count submit-button clicks or failed validation as leads. Never send form field values or other personal data. |
| Outbound clicks | `click` (Enhanced Measurement) | Enable **Outbound clicks** in the web stream's Enhanced Measurement settings. | GA4 collects outbound link-click details (including an outbound indicator and link URL/domain). Filter to outbound clicks in reports. Avoid also sending a duplicate custom outbound event. |

Use descriptive, stable event parameters, avoid high-cardinality custom dimensions, and never send personally identifiable information (PII). Register custom dimensions in GA4 only when a parameter needs to be available in standard reports; event collection itself does not require every parameter to become a registered dimension.

### Example GTM event setup

After GTM and GA4 are genuinely configured:

1. Configure one Google tag with the real `G-...` ID and a page-view trigger.
2. Enable built-in Click URL, Click Text and Click Classes variables.
3. Create a link-click trigger for CTA links (`Click Classes` contains `btn`) and a GA4 Event tag named `cta_click`. Send a stable CTA identifier and, where appropriate, the destination URL.
4. Create a separate `contact_click` trigger for `mailto:`/`tel:` URLs if such links are added. Send only the method (for example, `mailto` or `tel`), not the destination itself.
5. For a future form, trigger `generate_lead` only on confirmed success. Prefer a success callback or dedicated confirmation view and guard against duplicate firing.
6. Enable outbound click Enhanced Measurement in GA4 instead of implementing a second competing outbound-click event.
7. Test with GTM Preview and GA4 DebugView/Realtime. Check event names, parameters, one-event-per-action behavior, and consent behavior before publishing the container.

## 4. Marking conversions and linking Search Console

- In GA4, mark `generate_lead` as a **key event** only after a genuine successful lead flow exists and has been tested. CTA and contact clicks are normally diagnostic interactions, not completed conversions.
- Once Search Console is verified and GA4 is collecting real data, link the verified Search Console property to the GA4 property/web stream in GA4 Admin's product-link settings, if the account roles permit it.
- Search Console search clicks and GA4 organic sessions are different measures. They will not match one-for-one because of consent, browser/ad blocking, attribution/session rules, time zones and reporting delays.
- Exclude internal/developer traffic where appropriate and keep test traffic out of monthly reporting.

## Official references

- [Create a GA4 property and web data stream](https://support.google.com/analytics/answer/9304153?hl=en)
- [Automatically collected events](https://support.google.com/analytics/answer/9234069?hl=en)
- [Enhanced Measurement](https://support.google.com/analytics/answer/9216061?hl=en)
- [Custom events](https://support.google.com/analytics/answer/12229021?hl=en)
- [Recommended events](https://support.google.com/analytics/answer/9267735?hl=en)
- [Connect Search Console to Google Analytics](https://support.google.com/analytics/answer/10737381?hl=en)
- [Google tag event setup](https://developers.google.com/analytics/devguides/collection/ga4/events?client_type=gtag)
