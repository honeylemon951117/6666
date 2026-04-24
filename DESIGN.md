---
name: Taichung-E Portfolio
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
  on-surface-variant: '#e9bcb6'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#af8782'
  outline-variant: '#5f3f3b'
  surface-tint: '#ffb4aa'
  primary: '#ffb4aa'
  on-primary: '#690003'
  primary-container: '#e60012'
  on-primary-container: '#fff7f6'
  inverse-primary: '#c0000d'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#737272'
  on-tertiary-container: '#fbf8f7'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad5'
  primary-fixed-dim: '#ffb4aa'
  on-primary-fixed: '#410001'
  on-primary-fixed-variant: '#930007'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  headline-xl:
    fontFamily: notoSerif
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 96px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: notoSerif
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-md:
    fontFamily: notoSerif
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: beVietnamPro
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  margin-page: 5vw
  gutter-grid: 32px
  stack-xl: 120px
  stack-lg: 64px
  stack-md: 32px
  stack-sm: 16px
---

## Brand & Style

This design system is built upon the concept of "Cinematic Gastronomy." It treats Taichung’s food scene not merely as a map, but as a high-end photography portfolio. The aesthetic follows an **Avant-garde Minimalism** approach, utilizing heavy negative space, extreme contrast, and a nocturnal atmosphere to make food photography appear like fine art.

The target audience consists of culinary enthusiasts and urban explorers who value aesthetic curation as much as flavor. The emotional response is intended to be intense, sophisticated, and exclusive. Every interface element is secondary to the imagery, acting as a gallery frame rather than a traditional utility.

## Colors

The palette is anchored in a "Deep Night" dark mode. The primary color is a vivid, aggressive red, used sparingly to draw attention to critical actions and navigation markers. 

- **Primary (Red):** Represents the heat of the wok and the pulse of Taichung’s night markets.
- **Neutral (Black/Ink):** The canvas. A pure black background ensures that photography colors pop without interference.
- **Secondary (White):** Reserved strictly for high-priority typography and thin-rule borders to maintain a high-contrast, editorial feel.

## Typography

Typography in this design system follows a strict hierarchy inspired by high-fashion magazines. 

**Headlines** utilize Noto Serif to provide an authoritative, literary feel that elevates the local food scene to "haute couture" status. Large headlines should use tighter letter spacing to create a sense of density.

**Body text and labels** use Be Vietnam Pro. Its contemporary, approachable nature balances the austerity of the serif headlines. Labels are frequently used in all-caps with generous tracking to serve as structural elements within the minimalist layout.

## Layout & Spacing

The layout utilizes a **Fixed 12-Column Grid** with exceptionally wide gutters to prevent visual clutter. 

- **Asymmetry:** Elements should often be offset from the grid (e.g., an image spanning columns 1-8 while text sits in columns 10-12) to create an avant-garde, "editorial" rhythm.
- **Negative Space:** Vertical spacing is intentionally exaggerated. Sections are separated by large "voids" (stack-xl) to force the user to focus on one piece of content at a time.
- **Fluid Margins:** Page margins are calculated in viewport units to maintain the "full-screen gallery" feel across different device sizes.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layering and Z-axis Overlaps**. 

1. **Flat Layers:** Depth is created by placing high-saturation photography over matte black surfaces.
2. **Glass Accents:** For floating navigation or overlays, a subtle backdrop-blur (frosted glass) is used, but only with a dark tint to maintain the nocturnal aesthetic.
3. **Overlapping:** Text elements often overlap the edges of images by 20-40px. This creates a physical sense of depth without needing artificial dropshadows.
4. **Thin Outlines:** Instead of elevation, use 1px solid white or red borders to define boundaries between interactive zones.

## Shapes

The shape language is strictly **Architectural and Sharp**. 

All buttons, image containers, and input fields must have a 0px border radius. This geometric rigidity reinforces the avant-garde aesthetic and distinguishes the product from more consumer-grade, "bubbly" apps. Interactive elements rely on internal padding and typography for clarity rather than rounded corners.

## Components

### Buttons
- **Primary:** Solid Red background with White text. No border. Sharp corners.
- **Secondary:** Transparent background with a 1px White border. 
- **Interaction:** On hover, the primary button should invert (White background, Black text), and the secondary should fill with Red.

### Cards (The "Exhibit" Card)
- Cards are the primary vehicle for food photography. They feature full-bleed imagery with no visible borders.
- **Hover State:** A smooth `1.05x` zoom on the image, with the red title text appearing via a subtle slide-up animation.

### Navigation (The "Map-Bar")
- A minimalist bottom or side-docked bar using high-contrast icons.
- Active states are marked by a 1px red line extending the full length of the navigation item.

### Lists & Inputs
- **Lists:** Separated by thin 1px lines (#1A1A1A). Hovering over a list item triggers a background shift to a dark charcoal.
- **Inputs:** Underline-only style. When focused, the 1px white underline turns primary red with a smooth width transition.

### Interactive Map
- The map interface should be customized to a "Dark Mode" monochrome (Black/Grey) style, with Taichung food spots highlighted as vibrant Red "Coordinates" (circles).