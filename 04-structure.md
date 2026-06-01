# 04 — Site Structure & Layout

> Use this file when building navigation, page layouts, or any structural scaffolding.
> Paste this alongside 00-master-prompt.md when starting a new page or layout session.

---

## Site Map

| Page | Route | Priority | Notes |
|------|-------|----------|-------|
| Home | `/` | P1 | Primary landing page — all conversion paths start here |
| About / Our Story | `/about` | P1 | Humanize the brand; this is where trust is built |
| Purchase Loans | `/purchase-loans` | P1 | Primary service page for home buyers |
| Refinancing | `/refinancing` | P1 | Separate page — different audience, different pain points |
| First-Time Homebuyers | `/first-time-buyers` | P1 | High SEO value + strong emotional resonance |
| The Loan Process | `/loan-process` | P1 | Reduces anxiety; pre-qualifies expectations |
| Book a Consultation | `/book` | P1 | Primary conversion destination — GHL Calendar embed |
| Testimonials | `/testimonials` | P1 | Full testimonials page; key trust page |
| FAQ | `/faq` | P1 | Full FAQ — high value for SEO and objection handling |
| Privacy Policy | `/privacy` | P1 | Legal — keep simple |
| NMLS Disclosure | `/nmls-disclosure` | P1 | Regulatory — lists license info, DBA relationship, states |
| Blog / Resources | `/blog` | P2 | Local SEO plays — "how much house can I afford in Fort Wayne," first-time buyer guides, etc. |
| Mortgage Calculator | `/tools/calculator` | P2 | High-engagement tool; drives organic traffic |

---

## Navigation

**Header nav:**
- **Style:** Sticky top bar — transparent over hero, solid white on scroll
- **Logo position:** Left — use VSI logo from vsihomelending.com
- **Nav links:** About | Loan Types *(dropdown: Purchase Loans, Refinancing, First-Time Buyers)* | The Process | Testimonials | FAQ
- **CTA in nav:** Yes — "Book a Consultation" button in brand red (`#B03232`)
- **Mobile nav:** Hamburger → full-screen overlay with all links + CTA button
- **Transparent on hero?** Yes — becomes solid white with subtle shadow on scroll

---

## Homepage Section Order

1. **Hero**
   - Layout: Full-bleed lifestyle photography (family outside home, warm summer light). Left-aligned headline and subheadline on a subtle dark gradient overlay. Two CTAs below — primary "Book a Free Consultation" (red button) + secondary "See How It Works" (ghost button).
   - Formula: PAS — opens with the pain (confusing, noisy market), positions VSI as the clear alternative
   - Goal: Hook attention and drive to consultation booking or scroll deeper

2. **Trust Bar**
   - Layout: Slim horizontal band in warm cream (`#F8F4EE`) — 4 trust signals displayed with small icons: "20+ Years Experience" | "Indiana & Michigan" | "Same-Day Response" | "NMLS# 38072 | Equal Housing Opportunity"
   - Goal: Instant credibility immediately below the fold; no scrolling required

3. **Value Propositions**
   - Layout: 4-column icon + heading + short paragraph on desktop; 2-column on tablet; 1-column on mobile. Generous padding. Clean Lucide icons in brand red.
   - Formula: FAB — each prop is a feature → advantage → benefit
   - Goal: Answer "why VSI?" before the visitor asks it

4. **How It Works**
   - Layout: 3 steps in a horizontal row on desktop, vertical stack on mobile. Large numbered step indicators in brand red. Step title + 2–3 sentence description. Arrow connectors between steps.
   - Formula: StoryBrand 3-step plan
   - Goal: Make the path forward feel simple and achievable; reduce anxiety

5. **Loan Types**
   - Layout: 3 cards in a row — Purchase Loans, Refinancing, First-Time Buyers. Each card: full-bleed warm photography, loan type title, 2-sentence description, "Learn More" link. Hover: subtle lift + red accent border.
   - Formula: FAB per card
   - Goal: Segment visitors and direct them to the relevant service page

6. **Testimonials**
   - Layout: Horizontal carousel of quote cards — quote text, name, city, loan type. Warm cream background. Manual navigation + swipe on mobile. Show 3 cards on desktop, 1 on mobile.
   - Formula: Pure social proof — real quotes, specific outcomes
   - Goal: Build trust with real client voices

7. **About Teaser**
   - Layout: Two-column — left side: warm photo of the VSI team or principal; right side: 2–3 sentences of brand story + "Meet Our Team" link. Alternating layout (image right on this section for visual rhythm).
   - Formula: StoryBrand Guide — empathy first, authority second
   - Goal: Humanize the brand; put a face to the name before the visitor books

8. **FAQ Preview**
   - Layout: 4 accordion items — the 4 most common questions from 01-content.md. One column. "See all FAQs →" link below. Accordion: one open at a time.
   - Formula: PAS reversal — surface the objection, resolve it
   - Goal: Preemptively handle objections; reduce friction before booking

9. **Final CTA Band**
   - Layout: Full-width band in warm cream or light brand red tint. Large headline, 1-sentence subtext, single "Book a Free Consultation" button. No distractions.
   - Formula: AIDA compressed — attention (headline), desire (subtext), action (one button)
   - Goal: One last conversion push before the footer

10. **Footer**
    - See Footer section below

---

## Footer

**Structure:**
- **Background:** Navy (`#2D4264`) with white text
- **Columns:** 3 columns on desktop; stacked on mobile

- **Column 1 — Services:**
  Purchase Loans | Refinancing | First-Time Homebuyers | The Loan Process | Book a Consultation

- **Column 2 — Company:**
  About Us | Testimonials | FAQ | Blog & Resources *(P2)*

- **Column 3 — Legal:**
  Privacy Policy | NMLS Disclosure

**Content:**
- **Logo:** VSI Home Lending logo (white version or original — whichever is legible on navy)
- **Tagline:** Lending a Hand
- **Phone:** (260) 338-2561
- **Equal Housing Opportunity logo:** Display in footer — link to HUD.gov
- **Legal disclosure (verbatim):**
  *VSI Home Lending is a DBA of Polaris Home Funding Corp. NMLS# 38072. Licensed to conduct mortgage loan business in Indiana and Michigan. Equal Housing Opportunity. All loans subject to credit approval.*
- **Copyright:** © 2025 VSI Home Lending. All rights reserved.

---

## Component Needs

**Page-specific:**
- [ ] GHL Calendar embed widget (Book a Consultation page + homepage CTA)
- [ ] Testimonial carousel component
- [ ] Loan type card (photo + title + description + CTA link)
- [ ] Accordion component (FAQ)
- [ ] Trust bar strip (horizontal, icon + label)
- [ ] 404 page — branded, link back to home and booking page

---

## Responsive Behavior

| Section | Mobile (< 768px) | Tablet (768–1024px) | Desktop (> 1024px) |
|---------|------------------|---------------------|---------------------|
| Hero | Stacked — text on top, image fills full viewport | Same as desktop | Full-bleed image, left-aligned text |
| Trust Bar | 2×2 grid | Single row | Single row |
| Value Props | 1 column | 2 columns | 4 columns |
| How It Works | Vertical stack, numbered | Vertical stack | Horizontal 3-step row |
| Loan Type Cards | 1 column | 2 columns + 1 below | 3 columns side by side |
| Testimonials | Single card, swipe | 2 cards | 3 cards in carousel |
| About Teaser | Stacked — photo above text | Side by side | Side by side |
| FAQ Accordion | 1 column, full width | 1 column, 80% width | 1 column, 60% width centered |
| Footer | Stacked, all links visible | 2 columns | 3 columns |

---

## Interaction Patterns

- **Scroll behavior:** Smooth scroll
- **Sticky elements:** Nav only
- **Modal triggers:** No modals — all CTAs navigate to /book page or scroll to contact section
- **Carousel/slider behavior:** Manual navigation with dots; swipe on mobile; no auto-play
- **Accordion behavior:** One open at a time
- **Back to top button:** Yes — appears after scrolling past the hero
- **Hover effects:** Subtle card lift (translateY -2px), button color deepens, nav links get red underline

---

## Whitespace & Density

- **Section vertical padding:** Generous — 120px desktop / 80px mobile
- **Card internal padding:** Standard — 24px
- **Line height (body):** Standard — 1.6
- **Overall feel:** Open and airy — inspired by getaway.house; content breathes, nothing crowds
