# DESIGN.md — Signature Editorial Storefront System

## Core Direction
Avoid generic dropshipping aesthetics (neon accents, fake trust badges, centered walls of text, stark `#FFFFFF` everywhere). Aim for high-trust editorial D2C design (Aesop / Polene / Teenage Engineering style adapted to the niche).

## 1. Color & Contrast (`color_schemes` in `config/settings_data.json`)
- **60-30-10 Rule:**
  - 60% Breathing canvas (warm off-white `#FAF8F5`, linen `#F4F1EA`, or deep charcoal `#0E0E10` for luxury/tech).
  - 30% Secondary surface for cards, split panels, and subtle contrast blocks.
  - 10% Single decisive accent color for primary CTAs (WCAG AA contrast >= 4.5:1).
- Avoid pure `#000000` text on light backgrounds; use `#1A1A19` or `#18181B`.

## 2. Typography & Hierarchy
- Pair contrasting native Shopify/system fonts (no heavy third-party font scripts):
  - *Editorial / Craft / Beauty:* Serif headings (`Fraunces`, `Instrument Serif`, or `Playfair Display`) + clean Sans body (`Inter` or `DM Sans`).
  - *Tech / Sport / Modern:* Tight geometric Sans headings (`Space Grotesk` or `Plus Jakarta Sans`, `letter-spacing: -0.03em`) + readable Sans body.
- H1: `clamp(2.2rem, 5vw, 4.5rem)`, `line-height: 1.05`. Body: `>= 16px`, `line-height: 1.6`, max width `65ch`.

## 3. Homepage Rhythm (`templates/index.json`) — 6 to 7 Alternating Sections
1. **Clean Announcement Bar** (one factual perk, e.g., free shipping threshold).
2. **Editorial Full-Width Hero** (short headline <= 6 words, 1 crisp subheading, 1 primary CTA).
3. **Minimal Value Strip** (3–4 factual pillars with thin `stroke-width: 1.5` SVG icons).
4. **Featured Collection Grid** (3 desktop columns, consistent `4:5` image ratio, subtle `scale(1.03)` hover).
5. **50/50 Brand Story Split** (visual + concise brand manifesto & 3 concrete benefits).
6. **Asymmetric Bento / Why Us Grid** (clean CSS Grid layout).
7. **Accordion FAQ + Minimal Footer** (max 4 columns, newsletter, clear legal/policy links).

## 4. High-Converting Product Page (`templates/product.json`)
- Left: consistent-ratio media gallery.
- Right (sticky buy box): Breadcrumb -> Title -> Price -> 3 concise bullet benefits -> Clean variant selector -> Full-width Add to Cart -> Collapsible specs, shipping, and returns.

## 5. Micro-Interactions (Pure CSS)
- Smooth `cubic-bezier(0.22, 1, 0.36, 1)` transitions (`250ms–400ms`). Zero heavy JS animation libraries.
