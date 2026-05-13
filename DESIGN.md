---
name: Sin Prejuicio Art
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d0c5b2'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#99907e'
  outline-variant: '#4d4637'
  surface-tint: '#e6c364'
  primary: '#e6c364'
  on-primary: '#3d2e00'
  primary-container: '#c9a84c'
  on-primary-container: '#503d00'
  inverse-primary: '#755b00'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#c9c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#adabab'
  on-tertiary-container: '#40403f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe08f'
  primary-fixed-dim: '#e6c364'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#584400'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Bodoni Moda
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 80px
---

## Brand & Style

This design system is built upon a foundation of **Tactile Minimalism**. It balances the raw, edgy nature of tattoo culture with the refined precision of a high-end medical environment. The visual language conveys mastery and hygiene through high-contrast interfaces and generous negative space.

The aesthetic response is one of "Dark Luxury." By utilizing deep blacks and metallic accents, the system positions the studio as an artisanal boutique rather than a standard shop. Subtle background textures—reminiscent of slate or fine-grain leather—add a layer of physical depth, grounding the digital experience in the tactile reality of the craft. Transitions are deliberate and fluid, echoing the steady hand of an artist.

## Colors

The palette is strictly curated to emphasize prestige and clarity.

*   **Primary (Gold - #c9a84c):** Reserved for moments of high intent, such as active states, primary calls to action, and signature branding elements. It represents the "artistic spark."
*   **Neutral (Deep Black - #0a0a0a):** The canvas. Used for the primary background to eliminate distractions and allow the portfolio photography to pop.
*   **Surface Layers (#1a1a1a, #262626):** These secondary and tertiary shades are used for card backgrounds and navigation surfaces to provide structural depth without breaking the dark mode immersion.
*   **Foreground (White - #f0f0f0):** An off-white variant chosen to ensure high legibility while reducing eye strain against the deep black background.

## Typography

The typographic hierarchy relies on the tension between a high-contrast serif and a functional sans-serif.

**Bodoni Moda** serves as the display typeface. Its sharp serifs and dramatic stroke contrast evoke the precision of a needle and the elegance of classical art. It should be used for headings and impactful pull-quotes.

**Hanken Grotesk** is the utilitarian workhorse. It provides a clean, contemporary counterpoint that ensures technical information—such as aftercare instructions and pricing—is highly legible and professional. 

For navigation and small metadata, use the `label-caps` style to maintain an organized, catalog-like feel.

## Layout & Spacing

The layout utilizes a **Fixed Grid** system for desktop viewing to maintain a gallery-like focus, transitioning to a fluid model for mobile devices.

*   **Grid:** A 12-column grid with a 24px gutter. Content is generally contained within an 8-column central span for readability, while hero imagery and galleries may break out to the full 12 columns.
*   **Rhythm:** An 8px linear scale governs all padding and margins. 
*   **Verticality:** Section gaps are intentionally large (80px+) to allow the design to breathe, reinforcing the "premium" feel of the studio where nothing is rushed.
*   **Safe Areas:** Desktop layouts maintain a 5% minimum lateral margin, while mobile layouts use a 16px safe area.

## Elevation & Depth

This design system avoids traditional drop shadows in favor of **Tonal Layering** and **Subtle Textures**.

Depth is achieved by placing slightly lighter gray-black surfaces (#1a1a1a) over the deep black (#0a0a0a) background. To enhance the artistic feel, the primary background utilizes a subtle "slate" grain overlay at low opacity (3-5%). 

Interactive elements use "Gold Glow" borders rather than shadows. When a card or button is focused, a 1px solid gold border or a faint outer glow in the primary gold color indicates elevation. This creates a "backlit" effect that feels modern and high-end.

## Shapes

The shape language is primarily **Sharp and Architectural**. 

A minimal border radius of 4px (`0.25rem`) is applied to cards and input fields to prevent the UI from feeling overly aggressive, while maintaining a sense of precision. Icons should use sharp terminals and consistent 2px stroke weights. 

Dividers are thin (1px) and should use a gold-to-transparent gradient or a muted tertiary gray to separate content sections without adding visual clutter.

## Components

### Navigation
The navigation bar is fixed to the top of the viewport. It features a backdrop-blur effect (glassmorphism) over a semi-transparent black background, ensuring visibility over any scrollable content. A 1px gold hairline border defines the bottom edge.

### High-Impact Cards
Used for artist profiles and service categories.
*   **Idle:** Subtle slate texture with monochrome imagery.
*   **Hover:** Image transitions to full color, and a 1px gold border fades in. The card should slightly scale up (1.02x) with a 300ms ease-out transition.

### Filtered Galleries
A masonry-style layout with variable image heights to showcase the organic nature of tattoos. Filters appear as minimalist text-links (Label-caps) with a gold underline for the active state.

### Accordions
For FAQs and procedural info. Use a flat design with no background color. Headers are separated by 1px muted lines. The expansion icon is a sharp '+' that rotates 45 degrees to become an 'x' when open, finished in gold.

### Buttons
*   **Primary:** Solid gold background with deep black text. No border.
*   **Secondary:** Ghost style with a 1px gold border and gold text.
*   **Interaction:** Smooth 200ms background color shift on hover.