---
name: Cyber-Precision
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
  on-surface-variant: '#bbc9cf'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#859398'
  outline-variant: '#3c494e'
  surface-tint: '#3cd7ff'
  primary: '#a8e8ff'
  on-primary: '#003642'
  primary-container: '#00d4ff'
  on-primary-container: '#00586b'
  inverse-primary: '#00677e'
  secondary: '#f5fff3'
  on-secondary: '#003919'
  secondary-container: '#34ff8d'
  on-secondary-container: '#007239'
  tertiary: '#dddbff'
  on-tertiary: '#1000a9'
  tertiary-container: '#bcbdff'
  on-tertiary-container: '#3939c7'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b4ebff'
  primary-fixed-dim: '#3cd7ff'
  on-primary-fixed: '#001f27'
  on-primary-fixed-variant: '#004e5f'
  secondary-fixed: '#60ff99'
  secondary-fixed-dim: '#00e479'
  on-secondary-fixed: '#00210c'
  on-secondary-fixed-variant: '#005228'
  tertiary-fixed: '#e1e0ff'
  tertiary-fixed-dim: '#c0c1ff'
  on-tertiary-fixed: '#07006c'
  on-tertiary-fixed-variant: '#2f2ebe'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The design system is built upon a **Futuristic / Cyber-Tech** aesthetic, tailored for the high-speed, high-precision world of mobile device repair and refurbished retail. The goal is to evoke an immediate sense of technical mastery and "Express" reliability (*Confianza y Rapidez*).

The style merges **Glassmorphism** with **High-Contrast Neon Accents**. It utilizes deep, obsidian backgrounds to make vibrant electric blues and neon greens pop, simulating a high-end laboratory or a premium tech interface. The visual language is sharp, clean, and unmistakably modern, positioning the product as the premier tech destination in the Quito market.

## Colors
This design system operates exclusively in **Dark Mode** to emphasize its futuristic tech roots. 

- **Primary (Electric Blue):** Used for core actions, repair services, and technical branding. It represents the "Service" and "Precision" aspect.
- **Secondary (Neon Green):** Reserved for "Express" indicators, sales, "Available Now" statuses, and success states. It represents growth and refurbished quality.
- **Backgrounds:** The foundation is a deep obsidian (#0D0D0D), providing maximum contrast for the neon accents.
- **Gradients:** Use linear gradients from Primary to Secondary for high-impact marketing sections to bridge the gap between service and sales.

## Typography
The typography strategy balances geometric personality with technical precision.

- **Headlines (Sora):** A geometric sans-serif with a futuristic edge. Use Bold weights for "Display" levels to command attention in promotional banners.
- **Body & Technical Data (Geist):** A highly legible, developer-centric font that feels "engineered." This is used for all descriptive text, technical specs for phones, and repair pricing.
- **Labels:** Always in Geist, often uppercase with slight letter spacing to mimic serial numbers or technical schematics.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a 12-column structure for desktop and a 4-column structure for mobile. 

- **Rhythm:** An 8px base unit drives all padding and margin decisions. 
- **Density:** Elements should feel "tight" and efficient, avoiding excessive whitespace that might dilute the technical, data-rich feel.
- **Reflow:** On mobile, complex tables (like phone specs) should transition into card-based layouts or horizontally scrollable modules to maintain readability without shrinking text.

## Elevation & Depth
Depth is achieved through **Luminescent Layering** rather than traditional shadows.

- **Glassmorphism:** Surfaces use a semi-transparent dark fill (e.g., `rgba(255, 255, 255, 0.05)`) with a `backdrop-filter: blur(12px)`.
- **Neon Glows:** High-priority elements (like the "Start Repair" button) use an outer glow (`box-shadow`) matching the primary color with low opacity (20-30%) to simulate a light-emitting screen.
- **Borders:** Instead of shadows, use 1px semi-transparent borders to define edges. For active states, these borders transition to the Primary Electric Blue.

## Shapes
The shape language is **Modern Rounded**. 

- **Buttons & Inputs:** Use the `rounded-lg` (16px) setting to provide a tactile, premium feel that mimics the rounded corners of modern smartphones.
- **Cards:** Use `rounded-xl` (24px) for main containers to create a distinct, nested look within the glassmorphic layers.
- **Icons:** Should be monolinear and geometric, matching the stroke weight of the typography.

## Components
- **Buttons:** Primary buttons feature a solid Electric Blue fill with a subtle "inner glow" and a stronger outer glow on hover. Secondary buttons for sales use the Neon Green.
- **Cards (The "Device Card"):** Used for refurbished sales. Features a glassmorphic background, a sharp 1px border, and a "Spec Label" in the top right (e.g., "128GB", "Batería 100%").
- **Inputs:** Dark backgrounds with a 1px border that glows Electric Blue when focused. Labels sit just above the field in Geist Mono.
- **Status Chips:** Small, pill-shaped indicators for repair progress: "En Diagnóstico" (Blue), "Reparando" (Yellow/Indigo), "Listo para Entrega" (Neon Green).
- **Service Sliders:** Interactive components that allow users to select their device model and common issues (Screen, Battery, Port) with immediate price estimates.