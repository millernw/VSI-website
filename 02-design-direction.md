# 02 — Design Direction

> Use this file when building any UI component, page layout, or visual element.
> Paste this alongside 00-master-prompt.md when starting a design-heavy build.

---

## Aesthetic Direction

- **Vibe keywords:** Family-oriented, bright, clean, trustworthy, professional
- **Overall tone:** Warm and credible — approachable enough to feel human, polished enough to feel safe trusting with a major financial decision
- **Light or dark theme:** Light throughout
- **Density:** Airy and open with generous whitespace — sections breathe, content doesn't crowd

---

## Color Palette

> Brand red and navy are pulled from the existing VSI logo. Warm cream and amber are suggested to complement and add warmth. Confirm before building.

| Role | Hex | Usage |
|------|-----|-------|
| Background | `#FFFFFF` | Main page background |
| Surface | `#F8F4EE` | Cards, section alternates, panels — warm cream inspired by getaway.house |
| Primary | `#B03232` | Brand red — logo, key headings, primary buttons |
| Accent | `#C8956C` | Warm amber/terracotta — hover states, highlights, decorative accents `[suggested — confirm]` |
| Navy | `#2D4264` | Footer background, secondary headings, nav |
| Text primary | `#1C2B3A` | All headings and body copy |
| Text secondary | `#6E7E8B` | Captions, labels, secondary info |
| Border | `#E8E2D9` | Dividers, card outlines — warm light gray |
| Success | `#4A7C59` | Confirmations, positive form states |
| Error | `#C0392B` | Warnings, error states |

---

## Typography

- **Heading font:** Playfair Display
  - Source: Google Fonts
  - Weight: 700 for H1, 600 for H2–H3
  - Feel: Editorial serif — warm, trustworthy, and distinctive without feeling stuffy. Matches the getaway.house editorial aesthetic and gives VSI a premium-but-human feel that separates it from generic bank websites.

- **Body font:** DM Sans
  - Source: Google Fonts
  - Weight: 400 regular, 500 medium
  - Feel: Clean, modern, highly legible — pairs well with Playfair Display without competing

- **Mono font:** Not needed for this project

- **Type scale:** Confident — H1 at 60–72px desktop / 36px mobile. Large enough to feel authoritative without being aggressive.

- **Letter spacing:** Slightly wide on all-caps labels and nav items (0.08em); normal on headings and body

---

## Reference Sites

**Sites I love (and what specifically I like):**

1. **getaway.house** (FAVORITE)
   What I like: Full-bleed lifestyle photography, minimal UI chrome, generous whitespace, warm editorial typography, aspirational and calm — feels like an experience, not a transaction. This is the primary visual reference.

2. **wealthfront.com**
   What I like: Clean fintech trust signals, large confident typography, masterful use of white space, photography of real people in real moments — professional without feeling cold.

3. **chime.com**
   What I like: Approachable and photography-forward, friendly and modern, makes a financial product feel warm and human.

4. **casabellafinancial.com**
   What I like: Local financial services positioning, professional warmth — good reference for credibility signals without feeling corporate.

**Sites I do NOT want to look like:**
- Any generic mortgage or bank website from the last decade — dark navy everywhere, stock photos of people signing papers, clipart house icons, crowded sidebars
- The current vsihomelending.com website — the design does not match the brand's warmth or the target aesthetic

---

## Layout & Spacing

- **Border radius:** Medium (8–12px) on cards and buttons; slightly softer than sharp but not pill-shaped
- **Shadow style:** Subtle — soft elevation shadow on cards only (no dramatic drop shadows)
- **Grid system:** 12-column, max content width 1200px centered
- **Section padding:** Generous — 120px vertical on desktop, 80px on mobile
- **Max content width:** 1200px centered with edge padding

---

## Animation & Motion

- **Animation level:** Expressive — scroll-triggered section reveals, smooth transitions, subtle parallax on hero image
- **Preferred animation style:** Fade-in + slide-up on scroll for sections and cards; parallax depth on hero photography
- **Hover states:** Smooth color shift on buttons (red → deeper red); subtle lift (translateY -2px) on cards
- **Page load animation:** Subtle fade-in on hero text — not a full splash screen
- **Transition speed:** Standard (250–300ms) — smooth but never sluggish

---

## Imagery & Media

- **Photography style:** Bright summer lifestyle — families outside homes, genuine moments, warm golden-hour light. Pull existing photos from vsihomelending.com first; supplement with high-quality Unsplash/Pexels imagery of real homes and families. No cold, overlit studio shots.
- **Illustration style:** None — photography only
- **Icon set:** Lucide icons — clean, consistent, lightweight
- **Video usage:** None at launch

---

## What to Absolutely Avoid

- NO stock photos of people in suits shaking hands or signing papers at a desk
- NO dark navy as the primary page background — navy is for footer and accents only
- NO generic mortgage clipart — house outlines, key graphics, calculator icons used as decoration
- NO cold blue-white color schemes — this is a warm brand
- NO Inter, Roboto, or Arial fonts
- NO purple or blue gradients as hero backgrounds
- NO Lorem Ipsum or placeholder text in any build session
- NO generic SaaS look — this should feel like a warm, premium service brand, not a software product
