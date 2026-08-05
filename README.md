# Harbour — static site

## Going live
1. **Domain:** the build uses `https://www.joinharbour.com` as a placeholder canonical. When your real domain is confirmed, change `DOMAIN` in the build script (or ask for a rebuilt zip) so canonicals, schema, OG tags, sitemap and robots.txt all update together. Set the Plausible `data-domain` attribute (currently `REPLACE-WITH-LIVE-DOMAIN`) in each page's head to your live domain.
2. **Hosting:** any static host (Cloudflare Pages, Netlify, S3). Upload the folder as-is; clean URLs work via the folder/index.html structure. 404.html is picked up automatically by most hosts.
3. **Addresses:** replace the two `[Practice address]` placeholders (Jersey and Guernsey pages).

## The signup form
- The form POSTs JSON to the URL in `data-endpoint` on `#consult-form` (currently empty — the form still shows success states without it, so demos work).
- Payloads: `{type:"signup", email, name?, phone?, island?, area?, interest?: string|string[], referred_by?, message?, consent:"on"}` then optionally `{type:"booking_request", email, day, time}`.
- `interest` arrives as an array when several boxes are ticked. Route `area` + `interest` + `message` to the team's prep notes so every plans chat starts informed; `Any Port (all practices)` flags add-on demand; `Already a Bio Dental patient` routes existing patients to standard terms (the fence).
- Evening plans-chat slots are 5:40–7:00pm — staff the rota before launch.

## Contact policy
No phone numbers are displayed anywhere; all contact is via hello@joinharbour.com (swap for your real address group-wide before launch — it appears in footer, join, emergency pages and privacy/terms). Emergency pages use mailto links pre-marked urgent: set an inbox rule that pings the front desk on subject "Dental emergency".

## SEO
- Submit `sitemap.xml` in Google Search Console after launch (26 URLs).
- Create/claim Google Business Profiles for both practices (category: Dentist), matching the site's addresses; GBP requires a phone number even though the site doesn't show one.
- Reviews are the war: build a steady flow of Google reviews per island.
- OG share image at `/assets/og-harbour.jpg`; favicon at `/assets/favicon.png`.

## Images
All AI images are watermark-cleaned. Clinician/team photos must be REAL photography — never AI. The Guernsey page currently has no image (St Peter Port shot still to generate).
