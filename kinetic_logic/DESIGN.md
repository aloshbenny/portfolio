---
name: Kinetic Logic
colors:
  surface: '#faf8ff'
  surface-dim: '#cdd9ff'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#e9edff'
  surface-container-high: '#e1e8ff'
  surface-container-highest: '#d9e2ff'
  on-surface: '#213256'
  on-surface-variant: '#4e5e85'
  inverse-surface: '#050e20'
  inverse-on-surface: '#959cb5'
  outline: '#6a7aa3'
  outline-variant: '#a1b1dd'
  surface-tint: '#385ca9'
  primary: '#385ca9'
  on-primary: '#f9f8ff'
  primary-container: '#a8c0ff'
  on-primary-container: '#073884'
  inverse-primary: '#87aafc'
  secondary: '#3d6759'
  on-secondary: '#e4fff3'
  secondary-container: '#cdfbe8'
  on-secondary-container: '#386254'
  tertiary: '#006d4f'
  on-tertiary: '#e5fff0'
  tertiary-container: '#8cfecf'
  on-tertiary-container: '#006146'
  error: '#ac3434'
  on-error: '#fff7f6'
  error-container: '#f56965'
  on-error-container: '#65000b'
  primary-fixed: '#a8c0ff'
  primary-fixed-dim: '#92b2ff'
  on-primary-fixed: '#00255d'
  on-primary-fixed-variant: '#17428d'
  secondary-fixed: '#cdfbe8'
  secondary-fixed-dim: '#bfecda'
  on-secondary-fixed: '#264f42'
  on-secondary-fixed-variant: '#436c5e'
  tertiary-fixed: '#8cfecf'
  tertiary-fixed-dim: '#7eefc2'
  on-tertiary-fixed: '#004d37'
  on-tertiary-fixed-variant: '#006d4f'
  primary-dim: '#2a509c'
  secondary-dim: '#315b4d'
  tertiary-dim: '#005f45'
  error-dim: '#70030f'
  background: '#faf8ff'
  on-background: '#213256'
  surface-variant: '#d9e2ff'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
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
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  section-padding: 120px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 64px
---

## Brand & Style

The design system is engineered for a high-end Computer Science portfolio, emphasizing clarity, technical precision, and academic rigor. The brand personality is "The Modern Architect"—sophisticated, intellectual, and highly organized. It targets recruiters at top-tier tech firms and research institutions who value structured thinking over visual noise.

The design style is **Expressive Modern** with a focus on **Minimalism**. It utilizes expansive whitespace to create a "gallery" feel, ensuring that code snippets and project case studies remain the focal point. Surfaces are kept clean with high-quality typography providing the primary visual interest. The updated color palette introduces a more vibrant, tech-forward energy while maintaining a professional and competent atmosphere.

## Colors

The palette has transitioned to an "Expressive Tech" foundation, blending professional blues and greens to evoke growth and innovation.

- **Primary (#5275C3):** A refined, mid-tone blue used for headlines, primary buttons, and heavy structural elements. It provides strong character while remaining highly accessible.
- **Secondary (#557F70):** A muted sage green used for supporting UI elements, signifying stability and precision.
- **Tertiary (#03936C):** A vibrant emerald green used for interactive cues, success states, and technical highlights.
- **Neutral (#6F778E):** A cool-toned grey-blue used for secondary text, metadata, and borders to maintain hierarchy.
- **Background (#F7F9FB):** A very light, airy off-white is used for the main canvas to maximize readability and the sense of space.

## Typography

This design system uses a dual-font strategy to balance character with utility. **Plus Jakarta Sans** provides a modern, slightly geometric feel for large headings, while **Inter** ensures maximum legibility for long-form case studies. **JetBrains Mono** is introduced as a specialized label font for technical metadata and code-related labels, reinforcing the student's identity as a developer.

- **Headlines:** Use tight letter-spacing for large displays to create a premium, editorial look.
- **Body:** Maintain generous line-heights (1.5–1.6) to reduce cognitive load during reading.
- **Monospace Labels:** Use uppercase for the `label-sm` role to distinguish technical categories (e.g., "ALGORITHMS", "REACT") from standard prose.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centered with a maximum width of 1200px. It utilizes a 12-column system for maximum flexibility in project grids.

- **Rhythm:** An 8px base unit governs all dimensions. 
- **Whitespace:** Section vertical padding is intentionally high (120px) to allow each project or section to be perceived as an independent thought.
- **Mobile Adaptivity:** At the 768px breakpoint, the grid transitions to a 1-column stack with 24px side margins. Section padding scales down to 64px to maintain momentum on smaller screens.
- **Sticky Navigation:** The header should be 80px in height, utilizing a semi-transparent background with a subtle blur to maintain context without obscuring content.

## Elevation & Depth

To maintain a clean and professional look, depth is communicated through **Ambient Shadows** and **Tonal Layers**.

- **Surface 0 (Background):** Light off-white (#F7F9FB).
- **Surface 1 (Cards/Containers):** Pure white background with a very soft, diffused shadow tinted with the Neutral hue (#6F778E) at low opacity.
- **Interactive State:** Upon hover, cards should elevate using a slightly more pronounced shadow and a subtle Y-axis lift (-4px).
- **Separation:** Use a 1px border (#6F778E at 20% opacity) for static elements like input fields or table rows instead of shadows to keep the UI from feeling "heavy."

## Shapes

The shape language is consistently "Rounded" to soften the technical nature of the content and make it feel more approachable and modern.

- **Components:** Standard buttons, input fields, and small chips use `0.5rem` (rounded-md).
- **Cards & Large Containers:** Project cards and featured sections use `1rem` (rounded-lg) to create a distinct visual container.
- **Interactive Elements:** Active states or selected tags may use the `rounded-xl` (1.5rem) setting to feel more "pill-like" and distinct from structural containers.

## Components

### Buttons
- **Primary:** Solid Primary Blue (#5275C3) with white text. 
- **Secondary:** Transparent background with a 1px border of Primary Blue.
- **Interaction:** Smooth 200ms transition on hover, shifting the background color slightly.

### Project Cards
- High-contrast typography for the project title.
- Image containers should have a `0.5rem` inner radius to sit neatly within the `1rem` card.
- Use the Tertiary Green color for "View Project" links or status indicators.

### Skill Grids
- Skills should be presented as "Chips" with a subtle Neutral background and Primary Blue text.
- Use `label-sm` (monospaced) for the text to emphasize the technical nature.

### Input Fields
- Clean, 1px border using the Neutral blue-grey. 
- On focus, the border transitions to Primary Blue with a soft 3px blue outer glow.
- Labels are positioned above the field using `body-md` with semi-bold weight.

### Sticky Navigation
- A horizontal bar with a high z-index.
- Links use `button` typography style with a subtle underline effect in Tertiary Green that appears on hover/active states.