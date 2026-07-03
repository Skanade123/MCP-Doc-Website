---
name: MCP Core Cyan-Deepsea
colors:
  surface: '#101416'
  surface-dim: '#101416'
  surface-bright: '#363a3c'
  surface-container-lowest: '#0b0f10'
  surface-container-low: '#181c1e'
  surface-container: '#1d2022'
  surface-container-high: '#272b2c'
  surface-container-highest: '#313537'
  on-surface: '#e0e3e5'
  on-surface-variant: '#bac9cc'
  inverse-surface: '#e0e3e5'
  inverse-on-surface: '#2d3133'
  outline: '#849396'
  outline-variant: '#3b494c'
  surface-tint: '#00daf3'
  primary: '#c3f5ff'
  on-primary: '#00363d'
  primary-container: '#00e5ff'
  on-primary-container: '#00626e'
  inverse-primary: '#006875'
  secondary: '#9ecfd8'
  on-secondary: '#00363d'
  secondary-container: '#194d56'
  on-secondary-container: '#8cbdc7'
  tertiary: '#eaedee'
  on-tertiary: '#2d3132'
  tertiary-container: '#ced1d2'
  on-tertiary-container: '#565a5b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#9cf0ff'
  primary-fixed-dim: '#00daf3'
  on-primary-fixed: '#001f24'
  on-primary-fixed-variant: '#004f58'
  secondary-fixed: '#b9ebf5'
  secondary-fixed-dim: '#9ecfd8'
  on-secondary-fixed: '#001f24'
  on-secondary-fixed-variant: '#194d56'
  tertiary-fixed: '#e0e3e4'
  tertiary-fixed-dim: '#c4c7c8'
  on-tertiary-fixed: '#181c1d'
  on-tertiary-fixed-variant: '#434748'
  background: '#101416'
  on-background: '#e0e3e5'
  surface-variant: '#313537'
  glass-bg: rgba(15, 23, 42, 0.4)
  terminal-green: '#4ade80'
  outline-cyan: rgba(195, 245, 255, 0.1)
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  mono-code:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style
MCP Core embodies a **Deep Tech / Futuristic** personality, blending the precision of high-end engineering with the accessibility of modern protocol standards. The brand is designed for developers and enterprise architects, evoking feelings of security, high throughput, and intelligence.

The visual style is a sophisticated mix of **Glassmorphism** and **Corporate Modernism**. It utilizes deep neutral backgrounds (Slate/Obsidian) contrasted against vibrant, bioluminescent Cyan accents. The interface relies on translucent layers, backdrop blurs, and "light edges" to simulate high-tech physical hardware or a terminal-based command center.

## Colors
The color palette is built on a high-contrast dark foundation. 
- **Primary Cyan (#00e5ff):** Used for key highlights, active states, and glowing node visualizations. It represents the "energy" of the protocol.
- **Deep Sea Background (#101415):** A matte, near-black slate that provides a stable, low-eye-strain environment for technical documentation.
- **Secondary Light Cyan (#c3f5ff):** Utilized for "light edges" (inner shadows) and muted text backgrounds.
- **Glass Effects:** Semi-transparent slate backgrounds with significant backdrop blurs (20px+) create the primary panel structure, allowing for complex background gradients to show through softly.

## Typography
The system uses a two-font approach:
1. **Inter:** The workhorse font for all structural UI and high-level messaging. It is selected for its high legibility in technical contexts.
2. **Geist:** Used for labels, small monospaced text, and terminal simulations. Its technical, developer-centric aesthetic reinforces the engineering focus of the platform.

Heading styles use tighter letter spacing to create a sense of density and authority, while body text maintains open leading (1.5x font size) for maximum readability. Display fonts scale aggressively for mobile to ensure the "standardizing" message remains impactful.

## Layout & Spacing
The layout follows a **Fixed Grid** system centered on a 1280px container. 
- **Desktop:** Generous 64px side margins ensure the technical content breathes. 
- **Mobile:** Margins compress to 20px. 
- **Grid:** A standard 12-column grid is used for the Bento-style feature sections, allowing for 2 or 3-column splits depending on content density.
- **Spacing Rhythm:** Based on an 8px base unit. Component internal padding usually falls at 16px (2 units) or 24px (3 units) for larger containers.

## Elevation & Depth
Elevation is achieved through **Material Stacking** rather than traditional drop shadows.
- **Base Layer:** The darkest `#101415` background.
- **Glass Panel Layer:** Uses `rgba(15, 23, 42, 0.4)` with a `blur(20px)` backdrop filter. 
- **Light Edge (Inner Elevation):** Every panel features a subtle 1px top-aligned inner shadow in light cyan `rgba(195, 245, 255, 0.1)` to simulate light hitting the edge of a glass pane.
- **Deep Shadows:** Large interactive blocks use wide, low-opacity black shadows (`rgba(0,0,0,0.3)`) to separate floating sections from the background without creating muddy visuals.

## Shapes
The shape language is primarily **Soft-Angular**. While there is roundedness, it is kept disciplined to maintain a "scientific instrument" look.
- **Default (2px - 4px):** Used for logos and small icons.
- **Large (8px):** Standard for feature cards and glass panels.
- **Extra Large (16px):** Used for main hero containers and call-to-action blocks.
- **Pill (Full):** Reserved exclusively for small labels (chips) and secondary "pill" buttons to distinguish them from structural blocks.

## Components
- **Buttons:** 
    - *Primary:* Solid Cyan `#00e5ff` with bold Inter text. Features a hover glow (cyan shadow).
    - *Glass/Secondary:* Translucent slate with 1px outline and white text.
- **Bento Cards:** Glass panels with 1px cyan-tinted borders and Inter headlines. Icons inside are housed in low-opacity cyan containers.
- **Terminal Simulation:** A specific Geist-monospaced component with `#4ade80` (green) status markers and simulated OS control buttons (red/yellow/green circles).
- **Navigation:** Top app bar uses `backdrop-blur-xl` and a 5% white bottom border to stay distinct while scrolling.
- **Chips/Labels:** Small caps Geist typography in a 10% opacity Primary container.
