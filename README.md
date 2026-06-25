# مجوهرات العطاس — Attas Jewelry

Demo website built by **ARO Solutions** as an agency pitch.

| | |
|---|---|
| **Business** | مجوهرات العطاس — Attas Jewelry |
| **Category** | Jewelry store |
| **Location** | Salah Al-Shemat St 13, Avenue Mall, Swefieh, Amman, Jordan |
| **pitch_type** | `site` |
| **Build date** | 2026-06-25 |
| **Demo URL** | https://aro-software.github.io/demo-attas-jewelry/ |

## Overview
A single-page, static, **Arabic-first (RTL)** demo site for a boutique jeweller inside
Avenue Mall, Swefieh. Art direction: bright atelier luxury — pearl/ivory canvas, real 21k
gold as the metal accent, and a deep bordeaux pulled from the store's own gift-bag branding.
A geometric Kufic-inspired seal is recreated as an inline SVG wordmark.

### Sections (in order)
1. Hero (مجوهراتٌ تُروى كحكاية)
2. About — نبذة عنّا
3. Collections — المجموعات (bridal · everyday · gifting)
4. Gallery — المعرض (real store photos)
5. Hours + Map — ساعات العمل والموقع (Google Maps embed + directions button)
6. Contact — تواصل معنا (WhatsApp CTA · phone · Instagram)

### Highlights
- `<html lang="ar" dir="rtl">`, fluent MSA copy throughout.
- Mobile-first; 44px+ tap targets; fluid `clamp()` type; no horizontal scroll at 375px.
- Tasteful 60fps motion (hero entrance, IntersectionObserver reveal, sticky condensing
  header, gentle parallax) — transform/opacity only, `prefers-reduced-motion` respected.
- WhatsApp CTA → https://wa.me/962798888658 ; phone `tel:+962798888658` ; Instagram.
- Credit: «صُمّم بواسطة ARO Solutions» → https://aro.solutions ; portfolio proof:
  Khalili Jewellery (https://khalilijewellery.com).
- Footer credit: **Demo by ARO Solutions**.

## Assets
Real store photos live in `assets/` (`photo-1.jpg` … `photo-4.jpg`), referenced locally —
no hotlinking.

## Tech
Static HTML + inline CSS/JS. No backend, no build step. Fonts: Reem Kufi, Aref Ruqaa,
Tajawal, Cormorant Garamond (Google Fonts).

---
Demo by ARO Solutions
