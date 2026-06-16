---
name: PathPilot AI Design System
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#00668a'
  on-secondary: '#ffffff'
  secondary-container: '#40c2fd'
  on-secondary-container: '#004d6a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#07006c'
  on-tertiary-container: '#7073ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#e1e0ff'
  tertiary-fixed-dim: '#c0c1ff'
  on-tertiary-fixed: '#07006c'
  on-tertiary-fixed-variant: '#2f2ebe'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-bold:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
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
  base: 4px
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2.5rem
  container-margin: 1.25rem
  gutter: 1rem
---

## Brand & Style
The design system embodies a **Modern Minimalist** aesthetic tailored for high-growth EdTech. It prioritizes clarity, forward-momentum, and professional trust. The brand personality is that of an "expert navigator"—intelligent, calm, and highly organized. 

Visual density is kept low to reduce cognitive load, allowing AI-generated career paths to remain the focal point. The style utilizes subtle depth through tonal layering and soft shadows to create a premium, tactile feel that distinguishes the product from traditional, data-heavy enterprise software.

## Colors
The palette is rooted in **Navy Blue (#0F172A)** to establish authority and professional grounding. **Pastel Blue (#38BDF8)** serves as the functional accent for interactive elements and progress indicators, reflecting the "pilot" or "guidance" aspect of the brand.

**Indigo/Purple (#6366F1)** is reserved for AI-augmented features, creating a distinct visual signature for machine-learning insights. The neutral scale relies on cool-toned slates to maintain a crisp, clean environment that feels expansive and modern.

## Typography
The system uses a dual-font strategy. **Plus Jakarta Sans** provides a friendly yet modern character for headlines, utilizing tight letter-spacing and heavy weights to create a strong visual hierarchy. **Inter** is used for all body and UI text to ensure maximum legibility and a systematic, clean feel.

To maintain readability on mobile-first layouts, body text never drops below 14px, and line-heights are generously set to 1.5x or higher to provide "breathing room" for dense educational content.

## Layout & Spacing
This design system follows a **8pt Grid System** to ensure mathematical harmony across all components. The layout is mobile-first, utilizing a fluid 4-column grid for handheld devices and scaling to a 12-column centered fixed grid (max-width: 1280px) for desktop.

Margins are generous (20px on mobile) to emphasize the premium nature of the app. Section spacing should follow a rhythmic progression—typically 40px or 64px between major content blocks to prevent visual clutter and guide the user's eye through the roadmap.

## Elevation & Depth
Depth is conveyed through **Ambient Shadows** and tonal layering. Rather than harsh borders, components use soft, multi-layered shadows with a slight navy tint (`rgba(15, 23, 42, 0.08)`) to appear as if they are floating gently above the surface.

- **Level 0 (Base):** Solid white or off-white background.
- **Level 1 (Cards):** 1px subtle slate border with a 4px blur shadow.
- **Level 2 (Modals/Dropdowns):** 16px blur shadow with 10% opacity, used for active navigational elements.
- **AI-Surfaces:** Use a 2px stroke gradient (Pastel Blue to Indigo) to signify AI-generated containers.

## Shapes
The shape language is defined by **Soft Geometricism**. A standard corner radius of 12px (`rounded-lg` in this system) is applied to cards and input fields to strike a balance between professional structure and modern friendliness. 

Smaller elements like tags or "chips" use a more aggressive 8px radius or full pills for status indicators. Interactive buttons utilize the 12px radius to maintain consistency with the primary card containers.

## Components
- **Buttons:** Primary buttons use a solid Navy background with white text. Secondary buttons use a Pastel Blue ghost style (transparent fill with a 1.5px border).
- **Premium Cards:** Elevated with 16px padding, a 12px border radius, and a subtle "Level 1" shadow. For AI-specific roadmap nodes, use a thin gradient border.
- **Input Fields:** 12px radius, light slate background (#F8FAFC), and a 2px Indigo border on focus.
- **Progress Trackers:** Custom "Path" components using thick 8px rounded lines and Pastel Blue fills to indicate completion.
- **Chips/Badges:** Small, semi-transparent Pastel Blue backgrounds with bold Navy text for skill labels and difficulty levels.
- **AI-Assistant Bubble:** Floating action button (FAB) style, using the Indigo/Purple gradient with a soft glow effect.