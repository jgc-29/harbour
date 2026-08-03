# Harbour — website

A fast, static, SEO-optimised site with clean URLs (no .html, no # links). Every page is a
self-contained `folder/index.html`, so any static host (Netlify, Vercel, Cloudflare Pages,
S3+CloudFront, or plain nginx/Apache) serves it at `/membership/`, `/join/` etc. automatically.

## Pages
/                  Home
/membership/       Plans, pricing, loyalty ladder, FAQ (FAQ + Product schema)
/jersey/           Jersey local-SEO landing page (Dentist/LocalBusiness schema)
/guernsey/         Guernsey local-SEO landing page (Dentist/LocalBusiness schema)
/harbour-at-work/  Corporate plans
/join/             Consultation sign-up form (the conversion page)
sitemap.xml, robots.txt

## Before launch — do these 6 things
1. **Domain:** replace `https://www.joinharbour.com` everywhere (it appears in canonicals,
   schema, sitemap.xml and robots.txt — a find-and-replace across the folder, or edit
   `DOMAIN` in build/assemble.py and rebuild). Recommended: register **harbour.je** and
   **harbour.gg**, pick one as canonical, 301-redirect the other.
2. **Form endpoint:** in `/join/index.html`, set the `data-endpoint` attribute on
   `#consult-form` to your form handler URL (your CRM webhook, or a service like Formspree/
   Basin). It POSTs JSON: name, email, phone, island, interest, message, consent. Until an
   endpoint is set, the form validates and shows the success state without sending.
3. **Real details:** swap the placeholder practice addresses, phone numbers
   (01534/01481 000 000) and email throughout.
4. **Search Console:** verify the domain, submit `/sitemap.xml`.
5. **Google Business Profiles:** create/claim one per practice (Jersey + Guernsey),
   category "Dentist", linking to /jersey/ and /guernsey/ respectively — this drives the
   local map-pack results that matter most for "dentist jersey" searches.
6. **Reviews:** point your post-visit SMS review link at the Google profiles; review volume
   and recency are the biggest local ranking levers on small islands.

## SEO already built in
- Unique keyword-targeted titles/descriptions per page ("dental membership Jersey",
  "dentist Guernsey", "dental plan Channel Islands")
- Canonical URLs, Open Graph, en-GB locale
- JSON-LD structured data: Organization, WebSite, Product+Offers (plan pricing),
  FAQPage (eligible for rich results), Dentist/LocalBusiness per island, ContactPage
- Clean URL architecture with keyworded internal links between pages
- Semantic HTML, single h1 per page, mobile responsive, inlined CSS (fast first paint),
  no framework JS — only the tiny form/nav scripts

## Conversion design
Every page funnels to /join/: sticky-header CTA on all pages, hero CTAs, mid-page CTAs and
a closing CTA band. The /join/ form is deliberately short (name, email, phone, island +
optional interest/message), states "no obligation, no payment details", explains what
happens next, includes a consent checkbox aligned with Jersey/Guernsey data protection law,
and has a honeypot field for spam.

## Booking, analytics & images (added)
- **Evening booking step:** after signup, /join/ offers a slot request — next 5 weekdays, times 5:40–7:00pm only (by design: consultations sit after the clinical day). It POSTs `{type:"booking_request", email, day, time}` to the same `data-endpoint`; signups POST `{type:"signup", ...fields}`. Wire both into your CRM; slots are requests, confirmed by your team's email.
- **Analytics:** a Plausible snippet is in every head — set `data-domain` to your live domain (or swap for GA4). Custom events fired: `Signup`, `BookingRequest`. These are your only KPIs that matter.
- **OG image:** every page references `/assets/og-harbour.jpg` (1200×630) — create `/assets/` and drop it in; prompts provided in the launch assets pack.
- **Existing patients:** the interest field includes "I'm already a Bio Dental patient" — fence these leads from new-patient offers in your CRM rules.

- **Signup payload update:** `interest` now arrives as an array (checkboxes), plus `area` (parish/area) and `message` — route these to the team's prep notes so every plans chat starts informed. `Any Port (all practices)` interest flags add-on demand.
