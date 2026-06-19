---
name: Urban Sanctuary
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4c4451'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#7d7483'
  outline-variant: '#cec3d3'
  surface-tint: '#7b41b3'
  primary: '#2e0052'
  on-primary: '#ffffff'
  primary-container: '#4b0082'
  on-primary-container: '#ba7ef4'
  inverse-primary: '#ddb7ff'
  secondary: '#904d00'
  on-secondary: '#ffffff'
  secondary-container: '#fd8b00'
  on-secondary-container: '#603100'
  tertiary: '#2e0052'
  on-tertiary: '#ffffff'
  tertiary-container: '#4c0081'
  on-tertiary-container: '#c079ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#f0dbff'
  primary-fixed-dim: '#ddb7ff'
  on-primary-fixed: '#2c0050'
  on-primary-fixed-variant: '#622599'
  secondary-fixed: '#ffdcc3'
  secondary-fixed-dim: '#ffb77d'
  on-secondary-fixed: '#2f1500'
  on-secondary-fixed-variant: '#6e3900'
  tertiary-fixed: '#f1daff'
  tertiary-fixed-dim: '#dfb7ff'
  on-tertiary-fixed: '#2d004f'
  on-tertiary-fixed-variant: '#690cac'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  off-white: '#FAFAFA'
  slate-gray: '#334155'
  surface-soft: '#F1F5F9'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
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
    lineHeight: '1.6'
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 80px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style

The design system embodies the "Urban Sanctuary" philosophy—a tranquil retreat within the bustling city. The brand personality is **luxurious, serene, and professional**, striking a balance between high-end hospitality and the warmth of a comfortable home. 

The visual style is **Corporate / Modern** with a refined hospitality edge. It prioritizes clarity and calm through generous whitespace, high-quality imagery, and a structured layout that feels intentional rather than crowded. The interface should feel breathable and premium, using subtle depth to guide the user’s journey from exploration to booking.

## Colors

The palette transitions the brand from high-energy to sophisticated luxury. 
- **Royal Purple (#4B0082)** serves as the primary anchor, used for headers, primary actions, and brand-heavy moments to establish authority and elegance.
- **Vibrant Orange (#FF8C00)** is the strategic accent, reserved exclusively for primary Call-to-Action (CTA) buttons and critical price highlights to ensure high conversion and visual pop.
- **Warm Neutrals** define the "Sanctuary" feel. Backgrounds use **#FAFAFA** and **#F5F5F5** instead of pure white to reduce eye strain and provide a softer, more inviting canvas. 
- **Tertiary Purple (#690DAC)** is used for subtle accents, hover states, or icon backgrounds to maintain brand continuity without the heaviness of the primary shade.

## Typography

This design system uses a dual-font strategy to balance character with readability.
- **Montserrat** is the voice of the brand. It is used for all headlines and display text. Its geometric precision and modern feel communicate professionalism and luxury.
- **Inter** is the functional workhorse. Used for body copy, labels, and inputs, it provides exceptional legibility and a clean, neutral tone that doesn't compete with the headlines.

Scale headlines down for mobile devices to ensure the layout remains balanced. Use uppercase labels with slight tracking (letter spacing) for categories and overlines to add an editorial, high-end touch.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain a controlled, gallery-like experience, transitioning to a fluid model on smaller devices.

- **Desktop (1440px+):** 12-column grid with a 1280px max-width container. Margins are generous (64px) to emphasize the "Sanctuary" feel.
- **Tablet (768px - 1024px):** 8-column grid with 32px margins. 
- **Mobile (<768px):** 4-column grid with 20px margins.

Spacing rhythm is based on a **base-8 unit**. Use large vertical gaps (80px+) between major sections to let the content breathe. Elements within a card or component should use smaller increments (8px, 16px) to maintain grouping and hierarchy.

## Elevation & Depth

To achieve a "soft" and "refined" aesthetic, elevation is conveyed through **Ambient Shadows** and **Tonal Layers** rather than harsh outlines.

1.  **Low Elevation (Surface-level):** Use for cards and interactive tiles. A very soft, diffused shadow: `0 4px 20px rgba(75, 0, 130, 0.05)`. This adds a subtle hint of depth using a purple-tinted shadow.
2.  **High Elevation (Floating):** Use for navigation bars upon scroll and modals. A more pronounced but still soft shadow: `0 12px 40px rgba(0, 0, 0, 0.08)`.
3.  **Tonal Depth:** Deepen the background color slightly (e.g., from #FAFAFA to #F1F5F9) to distinguish between the main canvas and secondary content areas like footers or sidebars.

## Shapes

The shape language is defined by **comfort**. Sharp corners are avoided to maintain a welcoming atmosphere. 

- **Standard Elements:** Buttons, inputs, and small widgets use a base roundedness of **8px (0.5rem)**.
- **Large Containers:** Content cards, image containers, and section wrappers use **16px (1rem)** to emphasize the "soft" visual style.
- **Full Rounds:** Use pill shapes (100px) for tags, chips, and specific search bars to add variety and a modern touch.

## Components

### Buttons
- **Primary:** Solid #FF8C00 (Orange) with white text. High contrast for bookings. 8px corner radius.
- **Secondary:** Outlined with #4B0082 (Royal Purple). 1.5px border width.
- **Ghost:** Purple text only, used for secondary actions like "View More Details."

### Input Fields
- Backgrounds should be #FFFFFF with a subtle #E2E8F0 border. On focus, the border changes to #4B0082 with a soft purple outer glow.

### Cards (The "Property" Card)
- 16px corner radius. 
- Image at the top with a subtle zoom-on-hover effect.
- Content area with #334155 (Slate Gray) body text and #4B0082 (Royal Purple) for property titles.
- Subtle ambient shadow (Low Elevation) that intensifies slightly on hover.

### Chips & Tags
- Used for amenities (e.g., "Free Wi-Fi"). Pill-shaped with #F1F5F9 backgrounds and #4B0082 text.

### Navigation Bar
- Transparent background on landing, transitioning to #FAFAFA with a soft bottom shadow on scroll. Links use Montserrat Medium.