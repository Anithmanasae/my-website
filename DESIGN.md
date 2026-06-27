---
name: Kinetic Precision
colors:
  surface: '#0d150e'
  surface-dim: '#0d150e'
  surface-bright: '#333b33'
  surface-container-lowest: '#081009'
  surface-container-low: '#151e16'
  surface-container: '#19221a'
  surface-container-high: '#242c24'
  surface-container-highest: '#2e372e'
  on-surface: '#dce5d8'
  on-surface-variant: '#bbcbb9'
  inverse-surface: '#dce5d8'
  inverse-on-surface: '#2a332a'
  outline: '#869584'
  outline-variant: '#3c4a3d'
  surface-tint: '#3de273'
  primary: '#4ff07f'
  on-primary: '#003915'
  primary-container: '#25d366'
  on-primary-container: '#005523'
  inverse-primary: '#006d2f'
  secondary: '#c8c5ca'
  on-secondary: '#303033'
  secondary-container: '#47464a'
  on-secondary-container: '#b6b4b8'
  tertiary: '#ffc7b4'
  on-tertiary: '#581d05'
  tertiary-container: '#ffa07e'
  on-tertiary-container: '#78351b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#66ff8e'
  primary-fixed-dim: '#3de273'
  on-primary-fixed: '#002109'
  on-primary-fixed-variant: '#005322'
  secondary-fixed: '#e4e1e6'
  secondary-fixed-dim: '#c8c5ca'
  on-secondary-fixed: '#1b1b1e'
  on-secondary-fixed-variant: '#47464a'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59b'
  on-tertiary-fixed: '#380d00'
  on-tertiary-fixed-variant: '#763319'
  background: '#0d150e'
  on-background: '#dce5d8'
  surface-variant: '#2e372e'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.03em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  section-gap: 120px
  unit: 4px
---

## Brand & Style

The design system is engineered for a high-end development studio, projecting an image of technical mastery, speed, and obsessive attention to detail. The brand personality is "The Silent Architect"—sophisticated, efficient, and forward-thinking. 

The aesthetic combines **Ultra-Minimalism** with a **Tech-Brutalist** edge. It leverages heavy negative space to signify luxury and focus, while utilizing razor-sharp 1px borders and high-contrast typography to evoke a "Framer-like" professional tool environment. The emotional response should be one of absolute reliability and cutting-edge capability.

## Colors

This design system utilizes a "Deep Dark" palette to minimize eye strain and emphasize content through high-contrast accents.

- **Background & Surface:** The core UI uses a tiered dark approach. The base layer is pure ink (#09090B), while elevated surfaces and cards use a subtle lift (#18181B) to create depth without relying on heavy shadows.
- **Accent:** "WhatsApp Green" (#25D366) is reserved strictly for primary calls to action, success states, and critical technical indicators. It provides a high-energy punch against the monochromatic base.
- **Functional Grays:** Borders use #27272A to maintain a crisp, structural feel that disappears into the background until focused upon.

## Typography

Typography is the primary driver of the design system's hierarchy. 

- **Headlines:** Plus Jakarta Sans is used in bold and extra-bold weights. Tight letter-spacing and aggressive line-heights are required for large display text to create a compact, "engineered" look.
- **Body:** Inter provides maximum legibility for technical documentation and studio insights. It remains neutral, allowing the headlines to carry the brand's personality.
- **Labels:** Small labels and captions should utilize slightly increased letter-spacing and medium-to-bold weights for clarity on dark backgrounds.

## Layout & Spacing

The layout philosophy follows a **Modular Grid** model. 

- **Grid:** A 12-column grid is used for desktop, 8-column for tablet, and 4-column for mobile. 
- **Rhythm:** All spacing (padding, margins) must be multiples of the 4px base unit. 
- **Sectioning:** Large vertical gaps (120px+) are encouraged between major sections to emphasize the minimalist, premium nature of the studio's work.
- **Bento Logic:** Use "Bento-style" card layouts for portfolio items or service features, ensuring gutters are perfectly consistent (24px) to maintain the structural integrity of the "tech aesthetic."

## Elevation & Depth

In this dark-mode-first system, elevation is conveyed through **Value Shifting** and **Linear Strokes** rather than traditional shadows.

- **Tonal Layers:** The base background is #09090B. Level 1 surfaces (cards, navigation bars) use #18181B. 
- **Borders:** Every container must use a 1px solid border (#27272A). This defines the shape in the absence of heavy shadows.
- **Subtle Glow:** For the primary CTA or active states, a very faint, low-opacity green outer glow (color: #25D366, blur: 20px, opacity: 0.15) can be used to simulate a "display" or "screen" effect.
- **Interactive Depth:** On hover, cards may transition their border color from #27272A to #A1A1AA or #25D366 to indicate interactivity.

## Shapes

The design system favors a "Soft Tech" geometry. 

- **Corners:** Standard UI elements like inputs and buttons use a 0.25rem (4px) radius. Larger containers or "Bento" cards use a 0.75rem (12px) radius to differentiate them from functional UI components.
- **Icons:** Use linear, 2px stroke icons with "Square" or "Butt" caps to match the sharp, architectural nature of the typography. Avoid overly rounded or "bubbly" iconography.

## Components

- **Primary Button:** High-contrast background (#25D366) with bold, black text (#09090B). No rounded-pill shapes; use the 4px "Soft" radius. Text must be uppercase or semibold for maximum impact.
- **Secondary Button:** Ghost style with a 1px border (#27272A) and white text. On hover, the border becomes white.
- **Grid Cards:** Large, structured surfaces with #18181B background. Content within cards should have generous internal padding (32px or more).
- **Inputs:** Dark backgrounds (#09090B) with 1px borders. The border should turn #25D366 on focus. Use Inter for input text to ensure technical clarity.
- **Sticky Navigation:** A semi-transparent blur (Backdrop Filter: 12px) using #09090B at 80% opacity, with a 1px bottom border to separate it from the content scroll.
- **Chips/Badges:** Small, 12px font labels with a #27272A background and #A1A1AA text. Used for tagging tech stacks or project categories.