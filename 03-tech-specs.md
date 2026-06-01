# 03 — Technical Specs

> Use this file when scaffolding the project, setting up integrations, or making architecture decisions.
> Paste this alongside 00-master-prompt.md at the start of any technical build session.

---

## Framework & Output

- **Platform:** HighLevel (GoHighLevel) AI Studio — GHL-native website builder
- **Output format:** GHL-native website pages (not exported HTML/React/Next.js)
- **CSS approach:** GHL theme system and built-in style controls
- **JavaScript:** GHL-managed (no custom build step)
- **Package manager:** Not applicable — GHL managed

---

## Hosting & Deployment

- **Hosting target:** HighLevel (GHL managed hosting)
- **Custom domain:** Yes — vsihomelending.com (or new domain — confirm with client)
- **Environment:** GHL static + GHL serverless for forms and automations

---

## Integrations

> All integrations run through the GHL ecosystem. No third-party form or booking tools needed.

| Integration | Purpose | Notes |
|-------------|---------|-------|
| GHL CRM | All form submissions and consultation bookings feed into GHL pipeline | Configure lead pipeline stages: New Lead → Contacted → Qualified → Closed |
| GHL Calendar | Book a Consultation widget — embed on /book page and as CTA in homepage | Set up availability and confirmation automation in GHL |
| GHL Forms | Contact form, quick quote request form | Fields: Name, Email, Phone, Loan Type, Message |
| GHL Blog | CMS for future blog/resources section | P2 — configure after launch |
| GHL Automations | Follow-up sequences triggered by form submission and calendar booking | Build: immediate confirmation email → same-day follow-up SMS → 48hr nurture email |
| Google Analytics 4 | Traffic and conversion tracking | Embed GA4 Measurement ID in GHL site settings — configure in GHL's tracking code section |
| Equal Housing Opportunity badge | Legal requirement — footer image | Use official EHO logo, link to HUD.gov |
| NMLS disclosure | Legal requirement — footer text on every page | See compliance language in 01-content.md |

---

## Forms & Data Collection

| Form | Fields | Where Data Goes | Notes |
|------|--------|----------------|-------|
| Book a Consultation | GHL Calendar widget | GHL Calendar + CRM | Trigger confirmation email + SMS automation |
| Contact / Quick Quote | Name, Email, Phone, Loan Type, Message | GHL CRM | Trigger immediate notification to VSI team + confirmation to user |

---

## Authentication

- **Auth needed:** No — public marketing site only

---

## CMS & Content Management

- **CMS needed:** Yes — for future blog and resources
- **Who updates content:** Non-technical editor (VSI team)
- **CMS provider:** GHL Blog (built-in)
- **Content types managed via CMS:** Blog posts, market updates, homebuyer guides
- **Localization:** No

---

## Performance & SEO

- **SEO priority:** Important — local SEO is a primary acquisition channel for this business
- **GHL SEO settings:** Fill in page title and meta description for every page (see 01-content.md for homepage values; write equivalent for each inner page)
- **Image optimization:** Compress all photography before upload to GHL — target under 400KB per image, use WebP where GHL supports it
- **Sitemap:** GHL auto-generates — confirm it's enabled in site settings
- **Structured data:** Add LocalBusiness schema markup for VSI — name, address, phone, service area (Fort Wayne, IN; Indiana; Michigan)
- **Google Business:** Ensure vsihomelending.com is linked to Google Business profile for local search visibility

---

## Browser & Device Support

- **Minimum browser support:** Last 2 versions of Chrome, Firefox, Safari, Edge
- **Accessibility target:** WCAG AA best effort — proper heading hierarchy, alt text on all images, sufficient color contrast, keyboard-navigable forms

> Responsive breakpoints and layout behavior: see **04-structure.md**.

---

## Known Constraints

- **No specific interest rates may be advertised** — Reg Z trigger term rules require full APR disclosure if a rate is mentioned. Use "competitive rates" language and drive to a quote form instead.
- **No guarantee language** — "guaranteed approval," "lowest rates," "best rate" are prohibited. Flag any copy that makes a performance promise.
- **NMLS# 38072 required on every page footer** — as DBA of Polaris Home Funding Corp
- **Equal Housing Opportunity logo required** — display in footer of every page
- **State licensing disclosure required** — "Licensed to conduct mortgage loan business in Indiana and Michigan"
- **"Subject to credit approval" required** — near all loan-related CTAs and application links
- **No standard analytics that capture PII in URLs** — confirm GA4 is configured with data redaction enabled
