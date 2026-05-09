---
name: Aama
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#4a463f'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#7b776e'
  outline-variant: '#ccc6bc'
  surface-tint: '#625e56'
  primary: '#625e56'
  on-primary: '#ffffff'
  primary-container: '#faf3e8'
  on-primary-container: '#736f66'
  inverse-primary: '#ccc6bb'
  secondary: '#486646'
  on-secondary: '#ffffff'
  secondary-container: '#caecc3'
  on-secondary-container: '#4e6c4b'
  tertiary: '#7d5545'
  on-tertiary: '#ffffff'
  tertiary-container: '#fff1ed'
  on-tertiary-container: '#906554'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e8e2d7'
  primary-fixed-dim: '#ccc6bb'
  on-primary-fixed: '#1e1b15'
  on-primary-fixed-variant: '#4a463f'
  secondary-fixed: '#caecc3'
  secondary-fixed-dim: '#aecfa8'
  on-secondary-fixed: '#052108'
  on-secondary-fixed-variant: '#314d30'
  tertiary-fixed: '#ffdbce'
  tertiary-fixed-dim: '#f0bba7'
  on-tertiary-fixed: '#301408'
  on-tertiary-fixed-variant: '#623e2f'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  section-gap-desktop: 120px
  section-gap-mobile: 64px
  container-max-width: 1280px
  gutter: 24px
  margin-mobile: 20px
---

## Brand & Style

This design system embodies the essence of "Aama" (Mother), blending high-end luxury with the raw, comforting warmth of Himalayan heritage. The brand personality is deeply maternal—nurturing yet empowering, sophisticated yet grounded. 

The visual style is a fusion of **Minimalism** and **Tactile Aesthetics**. It prioritizes generous whitespace to create a sense of breathability and "calm in the chaos" of motherhood. Visual depth is achieved through soft fabric textures (cashmere, organic cotton) and photography that captures intimate, authentic moments. The UI should feel like a soft embrace: light, airy, and premium.

## Colors

The palette is inspired by natural Himalayan pigments and maternal warmth. 
- **Warm Cream (#FAF3E8):** The foundational canvas. It replaces pure white to reduce eye strain and provide a softer, more organic backdrop.
- **Sage Green (#8FAF8A):** Used for growth, tranquility, and secondary actions.
- **Dusty Rose (#E8B4A0):** A soft, nurturing accent for highlights and decorative elements.
- **Terracotta (#C2714F):** Reserved for high-emphasis call-to-actions, representing the earth and strength.
- **Deep Charcoal (#2C2C2C):** Ensures high legibility for all text, providing a grounded contrast to the airy palette.

## Typography

The typography strategy balances the elegance of the serif with the accessibility of a humanist sans-serif. 
- **Display & Headlines:** Use **Playfair Display**. It conveys a sense of luxury and timelessness. Use "Optical Sizing" where available to maintain delicacy at large scales.
- **Body & Interface:** Use **Be Vietnam Pro**. Its clean, humanist curves mirror the organic nature of the brand while ensuring maximum legibility for tired eyes.
- **Styling:** Headlines should utilize sentence-case for a more approachable tone, while small labels use uppercase with tracking for a sophisticated, editorial feel.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model on desktop (12 columns) and a **Fluid Grid** on mobile (4 columns). 

- **Generous Breathing Room:** Spacing is intentional and expansive. Avoid cluttering elements; the layout should feel as light as muslin fabric.
- **Vertical Rhythm:** Use an 8px base unit. Sections should be separated by significant vertical gaps to allow products and photography to shine.
- **Mobile Reflow:** On mobile, margins remain relatively wide (20px) to prevent the interface from feeling "pinched," maintaining the premium airy aesthetic.

## Elevation & Depth

Depth is communicated through **Tonal Layers** and **Ambient Shadows** rather than harsh borders.
- **Surface Tiers:** Use subtle shifts from Warm Cream (#FAF3E8) to a slightly darker cream or very pale Dusty Rose to define containers.
- **Shadows:** Use extremely diffused, low-opacity shadows (e.g., `box-shadow: 0 10px 40px rgba(44, 44, 44, 0.04)`). Shadows should feel like light passing through soft fabric, never heavy or "digital."
- **Glassmorphism:** Apply light backdrop blurs (10px - 15px) on navigation bars and floating modals to maintain a sense of environmental depth without losing the organic warmth.

## Shapes

The shape language is strictly **Rounded**. Sharp corners are avoided to evoke the softness of the female form and maternal comfort.
- **Primary Elements:** Buttons and input fields use a medium radius (0.5rem) to feel friendly and safe.
- **Cards & Large Containers:** Use `rounded-xl` (1.5rem) to emphasize the organic, "cushioned" feel of the brand.
- **Imagery:** Photography should occasionally use asymmetrical rounded corners or soft organic masks (blobs) to break the rigidity of the grid.

## Components

- **Buttons:** Primary buttons use the Terracotta fill with white text. Secondary buttons are Sage Green outlines or ghost buttons with deep charcoal text. All buttons feature high internal padding for a "lush" touch target.
- **Input Fields:** Use a subtle Sage Green bottom border or a very soft cream-colored fill. Focus states should be indicated by a gentle Dusty Rose glow.
- **Cards:** Product cards are "borderless," using the ambient shadow and generous internal padding. They rely on high-quality photography as the primary driver.
- **Chips/Tags:** Used for sizing and fabric types (e.g., "Himalayan Cashmere"). Use pill shapes with a 10% opacity Sage Green or Dusty Rose fill.
- **Navigation:** A minimalist top-centered or split logo nav. Use "Soft Fabric" dividers (very low contrast lines) only when absolutely necessary for structural clarity.
- **Specialty Components:** 
    - **Trimester Toggle:** A soft, sliding segmented control to filter products by pregnancy stage.
    - **Fabric Swatches:** Circular, textured previews of material quality.