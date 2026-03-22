# ADAS Aiming — Design System

## Overview

**Brand:** ADAS Aiming — Precision ADAS Calibration Tools  
**Target Audience:** Collision repair technicians, OEM dealerships, independent auto shops  
**Tone:** Authoritative, precise, direct. Physical product company — not a SaaS.  
**Design Direction:** Industrial-professional with restrained modernity. Think Hunter Engineering meets a well-told product story. Navy differentiates from the sea of red-branded competitors.

---

## Color System

### Primary Palette

| Name | Hex | Usage |
|------|-----|-------|
| **Navy** | `#032777` | Primary brand color, nav, headings, CTA background |
| **Navy Dark** | `#021A4E` | Dark sections, footer, hero background |
| **Navy Light** | `#0B3D91` | Hover states, secondary nav |
| **Steel** | `#6B7280` | Secondary text, borders, subtle UI |
| **Steel Light** | `#E5E7EB` | Dividers, light borders |
| **White** | `#FFFFFF` | Primary background, card backgrounds |
| **Off-White** | `#F8F9FA` | Alternate section backgrounds |

### Accent Palette

| Name | Hex | Usage |
|------|-----|-------|
| **Chrome** | `#C0C7D0` | Metallic accent — mimics CNC aluminum |
| **Amber** | `#F59E0B` | Badges only (Sale, Award, Patent) |
| **Success Green** | `#10B981` | "Made in USA", checkmarks |

### DO NOT USE
- Pure black (#000000) — use Navy Dark instead
- Bright red/orange — too common in competitor space
- Gradients (except subtle navy-to-navy-dark in hero)

---

## Typography

### Font Stack
```
Headings:   'Inter', system-ui, sans-serif  (weight: 700, 800)
Body:       'Inter', system-ui, sans-serif  (weight: 400, 500)
Mono/Specs: 'JetBrains Mono', monospace    (for specs/part numbers)
```

**Rationale:** Inter is professional, readable at all sizes, free, and works perfectly via CDN. The condensed geometric shapes feel engineered. JetBrains Mono for specs/part numbers reinforces precision.

### Type Scale (Tailwind classes)

| Element | Class | Size |
|---------|-------|------|
| Hero headline | `text-5xl md:text-7xl font-extrabold` | 48–72px |
| Section heading | `text-3xl md:text-4xl font-bold` | 30–36px |
| Product name | `text-2xl md:text-3xl font-bold` | 24–30px |
| Subheading | `text-xl font-semibold` | 20px |
| Body large | `text-lg` | 18px |
| Body | `text-base` | 16px |
| Caption/label | `text-sm` | 14px |
| Spec/mono | `text-sm font-mono` | 14px |
| Badge | `text-xs font-bold uppercase tracking-wider` | 12px |

---

## Spacing & Layout

### Section Rhythm
```
Section padding:  py-20 md:py-28   (80px / 112px)
Container max:    max-w-7xl mx-auto px-4 sm:px-6 lg:px-8
Content max:      max-w-3xl  (for text-heavy sections)
Product grid gap: gap-8 md:gap-12
```

### Card Pattern
```
bg-white rounded-sm shadow-sm border border-steel-light
p-6 md:p-8
```

Note: **`rounded-sm` (2px)** not `rounded-xl` — sharp edges signal industrial precision.

---

## Component Specs

### Navigation Bar
```
Background: bg-[#021A4E]  (Navy Dark, always dark)
Height: h-16 (64px)
Logo: left-aligned, h-8 (32px)
Links: text-white text-sm font-medium uppercase tracking-wide
CTA button: "Get a Quote" — navy-bordered white ghost button
Mobile: hamburger → full-width slide-down overlay
Scroll behavior: sticky, slight shadow on scroll
```

### Hero Section
```
Background: bg-[#021A4E] or bg-[#032777]
Min-height: min-h-screen or min-h-[80vh]
Headline: text-white, font-extrabold, leading-tight
Subheadline: text-[#C0C7D0] (chrome), text-xl
CTA buttons:
  Primary:  bg-white text-[#032777] font-bold px-8 py-3 rounded-sm
  Secondary: border border-white text-white px-8 py-3 rounded-sm
```

### Trust Bar
```
Background: bg-[#032777]
Items: text-white text-sm font-medium uppercase tracking-widest
Dividers: text-[#C0C7D0] / or |
Icons: inline SVG, 20px, text-[#C0C7D0]
4 items: PATENTED • MADE IN USA • LIFETIME WARRANTY • FREE TECH SUPPORT
```

### Product Gallery Component (Alpine.js)
```
x-data="{ activeImage: 0, images: [...] }"
Container: relative overflow-hidden aspect-[4/5] or aspect-[3/4]
Image: object-contain, transition-opacity 300ms
Prev/Next buttons: absolute, left-2/right-2, bg-white/80 backdrop-blur-sm
  Size: w-10 h-10 rounded-full flex items-center justify-center
  Icon: chevron SVG
Dot indicators: bottom, flex gap-2, w-2 h-2 rounded-full
  Active: bg-[#032777]
  Inactive: bg-[#C0C7D0]
```

### Product Section (Scroll Story Layout)
```
Pattern alternates: image-left/copy-right → image-right/copy-left
Product label: text-xs font-bold uppercase tracking-widest text-[#032777] mb-2
Product name: text-3xl font-bold text-[#021A4E] mb-4
Description: text-lg text-[#6B7280] mb-6
Price: text-2xl font-bold text-[#032777]
Feature list: check icon (green) + text-base text-gray-700
CTA: "View Full Details" or "Add to Cart" — navy button
Specs: monospace small table, border-top gray
```

### Feature Callout
```
Icon: 40px, text-[#032777]
Heading: text-base font-semibold
Body: text-sm text-[#6B7280]
```

### Testimonial Card
```
Background: bg-white border border-[#E5E7EB]
Quote icon: text-[#032777] opacity-20, very large (text-8xl)
Text: text-lg italic text-gray-700
Attribution: font-semibold text-[#021A4E] + text-sm text-[#6B7280] for company
```

### Section Divider
```
Use: subtle top border OR a 1px hr with border-[#E5E7EB]
Avoid: heavy decorative dividers
```

### CTA Button
```
Primary:  bg-[#032777] text-white px-6 py-3 font-semibold text-sm uppercase tracking-wide rounded-sm hover:bg-[#021A4E] transition
Secondary: border-2 border-[#032777] text-[#032777] px-6 py-3 font-semibold text-sm uppercase tracking-wide rounded-sm hover:bg-[#032777] hover:text-white transition
Ghost:     border border-white text-white px-6 py-3 font-semibold text-sm uppercase tracking-wide rounded-sm hover:bg-white hover:text-[#032777] transition
```

### Footer
```
Background: bg-[#021A4E]
Text: text-white / text-[#C0C7D0]
Logo: white version
3-column: Contact Info | Navigation | Social
Bottom bar: border-t border-white/10, copyright text-sm text-[#C0C7D0]
```

---

## Animation & Interaction

### Scroll Reveal (Alpine.js + Intersection Observer)
```
x-data="{ visible: false }"
x-intersect="visible = true"  (using Alpine Intersect plugin)
:class="{ 'opacity-100 translate-y-0': visible, 'opacity-0 translate-y-8': !visible }"
class="transition-all duration-700"
```

### Image Gallery Transitions
```
Fade cross-dissolve: 300ms ease-in-out
No sliding/carousel auto-play — user controls only
```

### Hover States
- Buttons: darken 10%, transition 150ms
- Cards: shadow lift (shadow-md), transition 200ms
- Links: underline from left (no color change on nav)

---

## Image Guidelines

### Product Images
- Background: clean white or near-white
- Orientation: portrait preferred for gallery (4:5 ratio)
- Quality: sharp, full resolution
- Alt text: always descriptive ("RCP-180 front radar calibration tool")

### Brand Images
- About hero: real workshop, not staged stock
- Office photo: real location shot

---

## What We Avoid
| ❌ Don't | ✅ Do Instead |
|----------|--------------|
| Rounded-xl pill buttons | Sharp rounded-sm (2px) |
| Auto-rotating carousels | Manual gallery with arrows |
| Glassmorphism / blur effects | Clean opaque surfaces |
| Gradient color washes | Flat navy with subtle shadows |
| Bouncing/pulse animations | Clean fade-in on scroll |
| Stock photo people | Real product + workshop shots |
| ALL CAPS EVERYTHING | Strategic caps for labels/badges |
| Centered text blocks >3 lines | Left-aligned for readability |
| Dark mode toggle | Single light mode with dark hero sections |

---

## Section Map (index.html)

```
1. <nav>         Sticky dark navbar
2. <section#hero> Dark hero — tagline + trust indicators
3. <section#trust-bar> 4-badge strip
4. <section#rcp-180>   Product story + gallery
5. <section#cjp-907>   Product story + gallery (reversed)
6. <section#rct-90>    Product story + gallery
7. <section#cjm-908>   Product story + gallery (reversed)
8. <section#why>   Brand story — "Built by Techs, For Techs"
9. <section#reviews>   Testimonials (2 cards)
10.<section#resources>  Pricing PDF + FAQ
11.<section#contact>    Contact form + info
12.<footer>        Dark footer
```

---

## Tech Stack

```html
<!-- Tailwind CSS via CDN -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Alpine.js v3 (interactivity: gallery, mobile menu, form, scroll) -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

<!-- HTMX (for contact form submission, future cart interactions) -->
<script src="https://unpkg.com/htmx.org@1.9.12"></script>

<!-- Inter font (Google Fonts) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<!-- JetBrains Mono (for specs) -->
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

---

## Tailwind Config (in <script> tag)

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        navy: {
          DEFAULT: '#032777',
          dark: '#021A4E',
          light: '#0B3D91',
        },
        steel: {
          DEFAULT: '#6B7280',
          light: '#E5E7EB',
          chrome: '#C0C7D0',
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      borderRadius: {
        sm: '2px',
      }
    }
  }
}
```
