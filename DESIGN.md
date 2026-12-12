---
name: Sunshine Cleaning Co.
colors:
  surface: '#fff9ec'
  surface-dim: '#e1dac3'
  surface-bright: '#fff9ec'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf3dc'
  surface-container: '#f5eed7'
  surface-container-high: '#f0e8d1'
  surface-container-highest: '#eae2cc'
  on-surface: '#1f1c0e'
  on-surface-variant: '#504533'
  inverse-surface: '#343021'
  inverse-on-surface: '#f8f0d9'
  outline: '#837561'
  outline-variant: '#d5c4ad'
  surface-tint: '#7d5800'
  primary: '#7d5800'
  on-primary: '#ffffff'
  primary-container: '#fdb927'
  on-primary-container: '#6c4c00'
  inverse-primary: '#ffba29'
  secondary: '#505f79'
  on-secondary: '#ffffff'
  secondary-container: '#d1e0ff'
  on-secondary-container: '#54637d'
  tertiary: '#1e648a'
  on-tertiary: '#ffffff'
  tertiary-container: '#8fccf7'
  on-tertiary-container: '#04577c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdea9'
  primary-fixed-dim: '#ffba29'
  on-primary-fixed: '#271900'
  on-primary-fixed-variant: '#5e4100'
  secondary-fixed: '#d5e3ff'
  secondary-fixed-dim: '#b8c7e5'
  on-secondary-fixed: '#0c1c32'
  on-secondary-fixed-variant: '#394760'
  tertiary-fixed: '#c8e6ff'
  tertiary-fixed-dim: '#91cdf8'
  on-tertiary-fixed: '#001e2e'
  on-tertiary-fixed-variant: '#004c6d'
  background: '#fff9ec'
  on-background: '#1f1c0e'
  surface-variant: '#eae2cc'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 56px
    fontWeight: '800'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.005em
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.06em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 3rem
---

## Brand & Style

This design system establishes a warm, trustworthy, and energetic visual identity for a residential and commercial cleaning service. It targets homeowners, busy families, and office managers who value reliability, thoroughness, and approachable professionalism. The UI evokes a sense of freshness, clarity, and optimism—communicating that a spotless space is effortless and dependable.

The aesthetic blends **Corporate / Modern** structure with **High-Contrast / Bold** color blocking:
- **Structured Clarity:** Alternating light and dark full-width sections create a clear visual rhythm, guiding visitors from quote requests to service benefits, social proof, and booking.
- **Warmth & Energy:** Replacing sterile, clinical tones with sunny yellow highlights, warm cream surfaces, and deep navy anchors makes the brand feel human, welcoming, and confident.
- **High-Contrast Legibility:** Crisp white cards, deep navy typography, and bold primary actions ensure effortless scanning across every device.

## Colors

The palette translates the brand's signature warmth and reliability into a high-contrast, accessible web system:

- **Sunny Yellow (`#FDB927`) — Primary:** Reserved for primary call-to-action buttons, key text highlights, active states, and prominent accents. Always pair with Deep Navy (`#1B2A41`) text on yellow surfaces to maintain strong contrast.
- **Deep Navy (`#1B2A41`) — Secondary:** Anchors dark hero overlays, featured dark sections, the footer, primary headings on light backgrounds, and button labels on yellow.
- **Steel Blue (`#4F8DB5`) — Tertiary:** Used for secondary accents, feature icons, subtle links, and supporting UI indicators.
- **Orange (`#E8691E`) — Accent:** Applied sparingly for small accents, thin decorative borders, and numbered step or feature badges.
- **Light Cream (`#FBF3DC`) — Neutral Surface:** Serves as the primary background for light sections, giving the page a warm, inviting canvas that softens the contrast between white cards and navy text.
- **Pure White (`#FFFFFF`) — Elevated Surface:** Used for cards, quote forms, and input fields to create crisp separation against Light Cream and Deep Navy backgrounds.

## Typography

The typographic hierarchy pairs **Plus Jakarta Sans** for headlines and interactive labels with **Work Sans** for body copy:

- **Headlines (`Plus Jakarta Sans`):** Geometric yet friendly, with slightly rounded terminals that echo the approachable brand personality. Use bold and extrabold weights (`700`–`800`) with tight letter-spacing for hero titles and section headers. Highlight key words in Sunny Yellow (`#FDB927`) on dark sections or Orange (`#E8691E`) / Steel Blue (`#4F8DB5`) on light sections.
- **Body Copy (`Work Sans`):** Clean, neutral, and highly legible at smaller sizes, ensuring service descriptions, testimonials, and form instructions read effortlessly.
- **Labels & Eyebrows (`Plus Jakarta Sans`):** Uppercase `label-sm` with wide tracking (`0.06em`) is used for section eyebrows (e.g., "WHO WE ARE", "WHY CHOOSE US") and category tags.
- **Responsive Scaling:** Display and large headline roles step down to mobile-specific tokens (`display-lg-mobile`, `headline-lg-mobile`) below `768px` to prevent awkward wrapping on narrow viewports.

## Layout & Spacing

The design system uses a **12-column fluid grid** constrained within a centered maximum container width of `1280px`, allowing full-bleed background sections (Deep Navy and Light Cream) to span edge-to-edge while keeping content aligned.

- **Desktop (`>= 1024px`):** 12 columns with `24px` (`1.5rem`) gutters and generous vertical section padding (`80px`–`96px`). Multi-column layouts—such as the 3-card benefits row, 4-column stats bar, and 2-column hero with inline quote form—align strictly to column spans.
- **Tablet (`768px – 1023px`):** Collapses to an 8-column grid. Three-column card rows reflow to 2 columns or a 2+1 stacked arrangement; the hero quote form stacks cleanly below the hero headline.
- **Mobile (`< 768px`):** Single-column fluid stack with `24px` (`1.5rem`) outer margins and `16px` (`1rem`) vertical gaps between cards.

## Elevation & Depth

Visual hierarchy relies on **tonal layering** and **subtle ambient shadows** rather than heavy borders:

- **Tonal Surface Contrast:** Alternating between Light Cream (`#FBF3DC`) and Deep Navy (`#1B2A41`) sections establishes immediate macro-level separation. Pure White (`#FFFFFF`) cards sit naturally on Light Cream surfaces without needing heavy outlines.
- **Ambient Shadows:** Elevated cards, the hero "Request A Quote" form, and floating rating badges use soft, diffused shadows tinted with Deep Navy (`rgba(27, 42, 65, 0.08)` with `24px` blur and `8px` Y-offset).
- **Thin Accent Borders:** Where crisp definition is needed—such as active form inputs, featured service cards, or numbered badges—use a `1px` border in Orange (`#E8691E`) or a low-opacity Steel Blue (`rgba(79, 141, 181, 0.25)`).

## Shapes

A **Rounded** (`roundedness: 2`) shape language reinforces the friendly, approachable nature of the brand:

- **Base Radius (`0.5rem` / `8px`):** Applied to form inputs, small badges, and secondary buttons.
- **Large Radius (`1rem` / `16px`):** Applied to content cards, blog thumbnails, and portfolio images.
- **Extra-Large Radius (`1.5rem` / `24px`):** Applied to featured containers such as the hero quote form and large split-feature cards.
- **Pill Shapes (`9999px`):** Reserved for primary CTA buttons, category chips, and circular icon containers.

## Components

### Buttons
- **Primary Button:** Pill-shaped (`9999px` radius), Sunny Yellow (`#FDB927`) background, Deep Navy (`#1B2A41`) bold label (`label-lg`), and an optional trailing circular arrow icon. On hover, darken slightly to `#EAA615` with a subtle lift.
- **Secondary / Outline Button:** Pill-shaped, transparent or White (`#FFFFFF`) background with a `1.5px` Deep Navy (`#1B2A41`) border and Deep Navy text. On dark sections, use a White border and White text.
- **Text / Link Button:** Steel Blue (`#4F8DB5`) or Deep Navy text with a small trailing arrow icon.

### Cards
- **Service & Benefit Cards:** Pure White (`#FFFFFF`) background, `1rem` (`16px`) corner radius, `1.5rem` (`24px`) internal padding, and soft navy-tinted ambient shadow. Include an Orange (`#E8691E`) numbered badge (e.g., `01`, `02`, `03`) in the top-left corner.
- **Dark Feature Cards:** Deep Navy (`#1B2A41`) or slightly lighter navy (`#243652`) surface with White body text, Sunny Yellow headings, and Steel Blue (`#4F8DB5`) icons.

### Chips & Badges
- **Category Chips:** Pill-shaped with Light Cream (`#FBF3DC`) or Steel Blue (`#4F8DB5`) tint and `label-sm` typography.
- **Number Badges:** Circular or softly rounded (`0.5rem`) badges in Orange (`#E8691E`) with White bold numerals for step indicators and card indices.

### Input Fields & Forms
- **Quote & Newsletter Inputs:** Pure White (`#FFFFFF`) background, `0.5rem` (`8px`) radius, `1px` neutral border (`rgba(27, 42, 65, 0.18)`), and `0.75rem`–`1rem` padding. Focus states highlight with a `2px` Steel Blue (`#4F8DB5`) or Sunny Yellow (`#FDB927`) ring.
- **Checkboxes & Radio Buttons:** `0.25rem` (`4px`) rounded square for checkboxes, circular for radios. Unchecked state uses a `1.5px` Deep Navy border; checked state fills with Sunny Yellow (`#FDB927`) and a Deep Navy checkmark.

### Lists & Navigation
- **Header & Footer:** Deep Navy (`#1B2A41`) background with White navigation links, Sunny Yellow (`#FDB927`) hover/active states, and a prominent Sunny Yellow "Get A Quote" CTA button.
- **Feature Lists:** Clean vertical stacks with Steel Blue (`#4F8DB5`) or Orange (`#E8691E`) checkmarks/icons aligned to `body-md` text.