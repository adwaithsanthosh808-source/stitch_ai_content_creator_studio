---
name: Vinci AI
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#bec6e0'
  on-secondary: '#283044'
  secondary-container: '#3f465c'
  on-secondary-container: '#adb4ce'
  tertiary: '#ffb869'
  on-tertiary: '#482900'
  tertiary-container: '#ca801e'
  on-tertiary-container: '#3f2300'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#ffdcbb'
  tertiary-fixed-dim: '#ffb869'
  on-tertiary-fixed: '#2c1700'
  on-tertiary-fixed-variant: '#673d00'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-sm:
    fontFamily: Sora
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  container-max: 1440px
  gutter: 24px
---

## Brand & Style
The design system is engineered for a high-end, AI-powered creative workspace. The brand personality is visionary, precise, and sophisticated, targeting professional creators who require a focused environment that feels both cutting-edge and dependable. 

The aesthetic leverages **Glassmorphism** and **Modern Dark** movements. It utilizes deep layering, translucent surfaces, and vibrant accent glows to create a sense of depth and digital craftsmanship. The emotional response should be one of "infinite possibility"—a dark canvas where creative tools feel illuminated and hyper-responsive.

## Colors
This design system operates on a deep, multi-tonal dark foundation. 

- **Primary (Electric Purple):** Used for primary actions, active states, and brand highlights. It represents the "spark" of creativity.
- **Secondary (Deep Slate):** The core workspace color. It provides a softer contrast than pure black, reducing eye strain during long creation sessions.
- **Accent (Neon Cyan):** Specifically reserved for AI-augmented features, processing states, and secondary calls to action to differentiate human-led vs. machine-assisted tasks.
- **Neutral:** A range of cool grays used for secondary text and borders to maintain hierarchy without competing with the vibrant accents.
- **Gradients:** Use linear gradients from Primary to Accent (135deg) for high-impact areas like premium feature cards or "Generate" buttons.

## Typography
The system uses a pairing of **Sora** for display and **Inter** for functional text. 

- **Sora** provides a geometric, tech-forward character for headlines, reinforcing the "AI" aspect of the product. 
- **Inter** ensures maximum legibility for tooltips, property panels, and long-form descriptions. 
- High contrast is maintained by using pure white (#FFFFFF) for headlines and a high-brightness gray (#E2E8F0) for body text. 
- Technical labels and button text should use increased letter spacing when set in uppercase to improve scanability.

## Layout & Spacing
The layout follows a **fluid grid** model with a 12-column structure for desktop. 

- **Workspace Logic:** Sidebars (Layers, Tools, Properties) are fixed-width (typically 280px or 320px) to maximize the fluid central "Canvas" area.
- **Margins:** Desktop uses 32px external margins; Mobile scales down to 16px.
- **Rhythm:** An 8px linear scale governs all padding and margins. Use 'md' (16px) for standard component grouping and 'lg' (24px) for section separation.
- **Safe Areas:** Ensure AI processing overlays have a 48px safety buffer from the edge of the screen on mobile devices.

## Elevation & Depth
Depth is created through **translucency** rather than traditional black shadows.

1.  **Base Layer:** The deepest level (#020617), representing the infinite canvas.
2.  **Surface Level:** Floating panels and toolbars use the `surface_glass` color with a 16px-24px Backdrop Blur.
3.  **Border Treatment:** Glass surfaces must have a 1px inner border (stroke) using a semi-transparent white (10-15% opacity) on the top/left and a darker tint on the bottom/right to simulate light hitting a glass edge.
4.  **Glows:** High-elevation elements (like active AI modals) use a subtle, diffused outer glow of the Accent color (#06B6D4) with a 40px blur at 15% opacity instead of a drop shadow.

## Shapes
The shape language is sophisticated and approachable. 

- **Standard Elements:** Buttons, inputs, and small cards use a 16px radius (`rounded-lg` in this system's scale).
- **Large Containers:** Main workspace panels and modals use a 24px radius (`rounded-xl`).
- **Icons:** Should follow a 2px stroke weight with slightly rounded joins to match the UI's geometry.
- **Pills:** Use for status indicators (e.g., "AI Processing", "Draft") to distinguish them from actionable buttons.

## Components
- **Buttons:** Primary buttons are solid Electric Purple with white text. AI-specific buttons use a gradient from Purple to Cyan. Ghost buttons use the subtle white glass border treatment.
- **Glass Cards:** Used for content templates. They feature a 20px blur, a 1px border, and a subtle "noise" texture overlay at 2% opacity to prevent banding in the dark gradients.
- **Input Fields:** Backgrounds are slightly darker than the surface they sit on. The focus state is indicated by a 1px Neon Cyan border and a soft Cyan outer glow.
- **Chips/Tags:** Small, pill-shaped elements with semi-transparent fills of the primary or accent colors (e.g., Purple at 10% opacity for categories).
- **AI Progress Bar:** A thin 4px bar using the Neon Cyan color with a "shimmer" animation effect moving from left to right.
- **Side Navigation:** Uses vertical iconography with a "High-Contrast" active state—the active icon glows with the primary color, while inactive icons remain neutral.