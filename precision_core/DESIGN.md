---
name: Precision Core
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c5c6cd'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8f9097'
  outline-variant: '#44474d'
  surface-tint: '#b9c7e4'
  primary: '#b9c7e4'
  on-primary: '#233148'
  primary-container: '#0a192f'
  on-primary-container: '#74829d'
  inverse-primary: '#515f78'
  secondary: '#aec6ff'
  on-secondary: '#002e6a'
  secondary-container: '#4f8eff'
  on-secondary-container: '#00275e'
  tertiary: '#3cd7ff'
  on-tertiary: '#003642'
  tertiary-container: '#001c24'
  on-tertiary-container: '#008eab'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#aec6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004396'
  tertiary-fixed: '#b4ebff'
  tertiary-fixed-dim: '#3cd7ff'
  on-tertiary-fixed: '#001f27'
  on-tertiary-fixed-variant: '#004e5f'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  headline-xl:
    fontFamily: Lexend
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Lexend
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Lexend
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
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
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is engineered to evoke a sense of high-tech reliability and expert precision. It targets a demographic that values technical mastery and premium service in the electronics sector. 

The aesthetic is a fusion of **Corporate Modernism** and **Subtle Glassmorphism**. It utilizes a deep, nocturnal foundation to make hardware components and vibrant UI accents pop with high-energy clarity. The interface should feel like a high-end diagnostic tool: fast, focused, and impeccably organized. We prioritize high-contrast readability and "agency-level" polish through the use of purposeful gradients and depth.

## Colors

The palette is built on a "Deep Sea" logic where depth is represented by darkening tones of blue and black.

- **Primary (#0A192F):** Used for main backgrounds and structural surfaces. It provides a more sophisticated alternative to pure black.
- **Secondary (#0077FF):** The "Electric Blue" used for primary actions and brand emphasis.
- **Tertiary (#00D4FF):** A vibrant "Cyan" reserved for accents, success states, and gradient highlights to simulate glowing electronics.
- **Background (#000000):** Used for the deepest layer of the UI to create an infinite canvas effect.
- **Text:** Pure white is used for headings to ensure maximum contrast. Light silver (#CCD6F6) is used for body text to reduce eye strain in dark mode while maintaining a "tech" feel.

## Typography

This design system utilizes **Lexend** for headings to leverage its hyper-readable, geometric construction which communicates engineering clarity. **Inter** is used for body text and UI labels due to its systematic, neutral character that performs exceptionally well at small sizes.

Headlines should be kept tight with slightly negative letter-spacing to feel "locked-in" and professional. Labels used for technical specs or categories should use the `label-sm` style with uppercase transformations to mimic industrial labeling.

## Layout & Spacing

The design system employs a **12-column fluid grid** for desktop and a **4-column grid** for mobile. We use an 8px linear scale for all spatial relationships.

- **Desktop:** 12 columns, 24px gutters, and 40px side margins. Large components (like service cards) should span 3 or 4 columns.
- **Mobile:** 4 columns, 16px gutters, and 16px side margins. 
- **Rhythm:** Vertical spacing between sections should be generous (80px to 120px) to allow the premium "glass" elements to breathe against the dark background.

## Elevation & Depth

Depth is achieved through **Glassmorphism** and **Tonal Layering** rather than traditional shadows.

1.  **Level 0 (Floor):** Pure Black (#000000).
2.  **Level 1 (Cards/Sections):** Deep Navy (#112240) with a 1px border of 10% white to define edges.
3.  **Level 2 (Modals/Popovers):** Semi-transparent Navy with a 20px backdrop-blur. 
4.  **Accent Depth:** Use subtle outer glows (using the Secondary Blue) for active states or "on" status indicators for electronics to simulate LED lighting. Shadows, when used, should be ultra-diffused and tinted with the Primary color (#0A192F) to prevent a "dirty" gray appearance.

## Shapes

The shape language is defined by **Large Roundedness**. This softens the technical nature of the engineering brand, making the expertise feel accessible and modern. 

- **Standard Cards:** Use 1rem (16px) radius.
- **Interactive Elements:** Buttons use a slightly smaller radius (0.5rem) to feel more precise.
- **Feature Blocks:** Can use up to 1.5rem (24px) for a soft, "high-end consumer electronics" feel.

## Components

### Buttons
- **Primary:** Gradient fill from Secondary (#0077FF) to Tertiary (#00D4FF). White text, bold weight.
- **Secondary:** Transparent background with a 2px border in Secondary Blue.
- **Hover States:** Increase brightness and add a subtle 4px outer glow in the accent color.

### Cards
- **Service Cards:** Background: #112240 at 80% opacity with backdrop-blur. 1px border (White @ 10%). Large iconography at the top left.
- **Interactive Cards:** On hover, the border color shifts to the Electric Blue accent.

### Inputs & Forms
- **Fields:** Solid dark background (#0A192F) with a subtle bottom border. Labels use `label-md`. 
- **Focus State:** Border glows with the Tertiary Cyan color.

### Icons
- Use **Line-art icons** with a consistent 2px stroke weight. 
- For electronics categories (Mobile, TV, Fans), use "duotone" variants where the primary path is White and the accent path is Cyan.

### Chips & Badges
- Used for "Repair Status" or "Availability." 
- Small, uppercase text with a pill-shaped background. Use low-opacity versions of the accent colors (e.g., Blue @ 15% opacity background with 100% opacity text).