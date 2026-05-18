---
name: Apex Precision
colors:
  surface: '#101417'
  surface-dim: '#101417'
  surface-bright: '#36393e'
  surface-container-lowest: '#0b0f12'
  surface-container-low: '#181c20'
  surface-container: '#1c2024'
  surface-container-high: '#272a2e'
  surface-container-highest: '#323539'
  on-surface: '#e0e2e8'
  on-surface-variant: '#c5c6ca'
  inverse-surface: '#e0e2e8'
  inverse-on-surface: '#2d3135'
  outline: '#8f9194'
  outline-variant: '#44474a'
  surface-tint: '#c6c6c9'
  primary: '#c6c6c9'
  on-primary: '#2f3133'
  primary-container: '#1a1c1e'
  on-primary-container: '#838486'
  inverse-primary: '#5d5e61'
  secondary: '#ffb4ab'
  on-secondary: '#690006'
  secondary-container: '#ce0117'
  on-secondary-container: '#ffdcd8'
  tertiary: '#c5c7c8'
  on-tertiary: '#2e3132'
  tertiary-container: '#191c1d'
  on-tertiary-container: '#828485'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e5'
  primary-fixed-dim: '#c6c6c9'
  on-primary-fixed: '#1a1c1e'
  on-primary-fixed-variant: '#454749'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ab'
  on-secondary-fixed: '#410002'
  on-secondary-fixed-variant: '#93000d'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#101417'
  on-background: '#e0e2e8'
  surface-variant: '#323539'
typography:
  headline-xl:
    fontFamily: Syne
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Syne
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Syne
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Syne
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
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
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  button-text:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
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
  margin-desktop: 48px
  section-gap: 80px
---

## Brand & Style

This design system establishes a high-end automotive workshop aesthetic that balances technical mastery with professional reliability. It moves away from high-octane "racing" tropes toward a more grounded, editorial execution. The brand personality is precise, authoritative, and sophisticated.

The visual style is **Corporate Modern with Industrial Accents**. It utilizes high-contrast typography and a structured grid to evoke a sense of organized, expert-level engineering. The emotional response should be one of total confidence—the feeling of entering a sterile, state-of-the-art service center where every tool has its place.

## Colors

The palette is rooted in a **60/30/10 distribution** to maintain a "Dark Mode" core while providing professional relief through neutral surfaces.

- **Primary (Deep Charcoal - #1A1C1E):** The foundation. Used for main backgrounds, headers, and deep containers.
- **Secondary (Crimson Red - #CE0217):** Used sparingly for critical CTAs, status indicators, and precision accents. It should feel intentional, not overwhelming.
- **Tertiary (Industrial Gray - #F1F2F3):** Used for section backgrounds, content cards, and surface separation to break up the charcoal mass.
- **Neutral (#8E9196):** Reserved for secondary text, borders, and inactive states.

The interface should feel architectural; use the light gray to define specific work zones or technical data panels against the dark charcoal canvas.

## Typography

The typography strategy pairs expressive, geometric headlines with high-performance grotesque and monospaced fonts for technical data.

- **Syne** is used for headlines. To maintain professionalism, avoid the "Extra Bold" weights; stick to Bold (700) for hero sections and Semi-Bold (600) for standard headings to ensure a clean, sharp edge.
- **Hanken Grotesk** serves as the primary body face. It provides a contemporary, clean-room feel that is highly legible for service descriptions and technical specifications.
- **JetBrains Mono** is introduced for small labels, data points, and SKU numbers to reinforce the "workshop" and "precision" narrative.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to mimic technical blueprints, transitioning to a fluid stack on mobile. 

- **Desktop:** 12-column grid with a 1280px max-width. Large 80px gaps between sections to allow the design to "breathe" like a high-end gallery.
- **Mobile:** Single column with 16px side margins. 
- **Rhythm:** Use an 8px base unit. Component padding should be generous (e.g., 16px vertical, 24px horizontal for buttons) to convey a premium, uncrowded feel.

Structure content using asymmetric layouts where data is grouped in "Technical Blocks" (using the Tertiary gray background) against the Primary charcoal background.

## Elevation & Depth

This design system avoids heavy shadows, instead using **Tonal Layering** and **Low-Contrast Outlines** to define hierarchy.

- **Level 0 (Floor):** Primary Charcoal (#1A1C1E).
- **Level 1 (Panels):** Tertiary Gray (#F1F2F3) or a slightly lighter charcoal variant.
- **Borders:** Use 1px solid borders in #8E9196 at 20% opacity to define card edges without creating visual noise.
- **Interactive States:** When hovering over an element, use a subtle 4px elevation with a very soft, neutralized shadow (e.g., 10% opacity black) to suggest tactile response.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a subtle nod to precision-machined parts—sharp enough to feel professional and technical, but with a slight radius to feel modern and accessible. 

- **Base Radius:** 4px for buttons, inputs, and small tags.
- **Large Radius:** 8px for containers and main content cards.
- **Exceptions:** Use 0px (Sharp) for vertical dividers and technical line accents to maintain the industrial edge.

## Components

- **Buttons:** Primary buttons use the Crimson Red (#CE0217) with white Hanken Grotesk text in all caps. Secondary buttons should be Ghost style with the #8E9196 border.
- **Input Fields:** Use the Tertiary Gray (#F1F2F3) for the background with a 1px bottom border. Labels should use the JetBrains Mono label-caps style.
- **Cards:** Content is housed in cards with 8px corner radii. Use the Tertiary Gray for "Information" cards and the Primary Charcoal for "Action" cards to create visual variety.
- **Data Tables:** Highly structured with 1px horizontal dividers. Use JetBrains Mono for all numeric values to emphasize precision.
- **Status Chips:** Small, rectangular chips with 2px radius. Use Crimson Red for "Alert/Urgent" and Charcoal for "Standard/Process."
- **Visual Accents:** Incorporate thin (1px) vertical and horizontal lines that extend beyond container edges to mimic architectural drafting lines.