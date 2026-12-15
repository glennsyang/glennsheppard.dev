---
name: Glenn Sheppard Portfolio
description: Single-page developer portfolio focused on fast scanability, proof through shipped work, and direct contact.
colors:
  primary: "#0250b0"
  secondary: "#016fa2"
  accent: "#02aab0"
  text-primary: "#272341"
  surface-dark: "#333333"
  surface-light: "#ffffff"
typography:
  display:
    fontFamily: "Montserrat, ui-sans-serif, system-ui, sans-serif"
    fontSize: "5.6rem"
    fontWeight: 700
    lineHeight: normal
    letterSpacing: normal
  headline:
    fontFamily: "Montserrat, ui-sans-serif, system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: 700
    lineHeight: normal
    letterSpacing: normal
  title:
    fontFamily: "Montserrat, ui-sans-serif, system-ui, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 700
    lineHeight: normal
    letterSpacing: normal
  body:
    fontFamily: "Montserrat, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.6rem"
    fontWeight: 400
    lineHeight: normal
    letterSpacing: normal
  label:
    fontFamily: "Montserrat, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.3rem"
    fontWeight: 400
    lineHeight: normal
    letterSpacing: normal
rounded:
  none: "0"
  sm: "0.25rem"
spacing:
  cta-y: "0.8rem"
  cta-x: "1.6rem"
  section-y: "5rem"
  section-title-gap: "4.5rem"
  container-gutter: "15px"
  project-row-gap: "8rem"
components:
  section-title:
    typography: "{typography.headline}"
  button-hero-default:
    textColor: "{colors.secondary}"
    rounded: "{rounded.none}"
    padding: "0.8rem 1.6rem"
    typography: "{typography.body}"
  button-hero-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface-light}"
  button-resume:
    textColor: "{colors.surface-light}"
    rounded: "{rounded.none}"
    padding: "0.8rem 1.6rem"
    typography: "{typography.body}"
  project-thumbnail:
    rounded: "{rounded.sm}"
    width: "100%"
  social-link:
    width: "5rem"
    height: "5rem"
---

# Design System: Glenn Sheppard Portfolio

## Overview

**Creative North Star: "The Signal Beacon"**

Direct, confident, and practical. Keep visual personality in the gradient accents while preserving fast scanability and low friction to contact.

The system keeps most surfaces flat and readable, then spends emphasis where proof and action matter: section transitions, gradient headline accents, and portfolio media previews. It is intentionally low-ornament in copy regions and selective with motion so the visitor can evaluate fit quickly and act.

**Key Characteristics:**

- High-contrast readability with restrained palette usage.
- Gradient accents as identity signatures, not full-page decoration.
- One-page section rhythm with clear visual breaks and direct CTAs.
- Flat baseline with targeted lift on project media and interactive affordances.

## Colors

A blue-to-teal gradient palette carries brand signal while white and deep neutrals keep content legible and uncluttered.

### Primary

- **Beacon Blue** (`#0250b0`): Core gradient anchor for section backgrounds and hero/button accent treatments.

### Secondary

- **Current Teal-Blue** (`#016fa2`): Gradient counterpart used in paired transitions, borders, and text accent fallbacks.

### Tertiary

- **Signal Cyan** (`#02aab0`): Accent reserve for emphasis points where a brighter note is needed.

### Neutral

- **Midnight Ink** (`#272341`): Primary text on light backgrounds.
- **Anchor Charcoal** (`#333333`): Footer surface and deep neutral block.
- **Paper White** (`#ffffff`): Base canvas and inverse text.

### Named Rules

**The Gradient-as-Signal Rule.** Use gradient color only for identity accents and primary action framing; preserve flat fills for long-form readability.

## Typography

**Display / Body / Label Fonts:** Montserrat with system sans fallbacks. The type voice is geometric and modern, prioritizing clean hierarchy and straightforward legibility.

### Hierarchy

- **Display** (700, `5.6rem`, normal line-height): Hero introduction and primary first impression.
- **Headline** (700, `4rem`, normal line-height): Section titles and major structure markers.
- **Title** (700, `2.5rem`, normal line-height): Project card headings and subsection anchors.
- **Body** (400, `1.6rem`, normal line-height): Main descriptive copy.
- **Label** (400, `1.3rem`, normal line-height): Footer/legal microcopy and auxiliary labels.

## Layout

The page uses a single-scroll section model with consistent vertical cadence (`5rem` section padding) and a centered container (`15px` gutters, max-widths at 540/720/960/1140px). Desktop sections are compositionally distinct through angled transitions and spacing offsets (for example projects pulling up against about/contact gradients), while mobile removes clipping and compresses spacing for linear scanability. Section titles maintain a stable rhythm (`4.5rem` below-title gap), and project rows hold generous separation (`8rem`) before collapsing on small screens.

## Elevation & Depth

Depth mode is **flat with targeted lift**. Most UI remains planar (text blocks, section backgrounds, footer links), while project thumbnails carry selective depth and tilt interaction to emphasize real work artifacts.

**Shadow Vocabulary**

- **Thumbnail Base Lift** (`0 6px 10px rgba(0, 0, 0, 0.08), 0 0 6px rgba(0, 0, 0, 0.05)`): Default project screenshot framing.
- **Thumbnail Hover Lift** (`0 12px 24px rgba(0, 0, 0, 0.12), 0 0 8px rgba(0, 0, 0, 0.06)`): Hover state paired with slight perspective tilt.
- **No-Shadow Mobile** (`none`): Mobile simplification that swaps lift for a light border (`1px solid #d2d2d2`).

### Named Rules

**The Proof-Only Depth Rule.** Spend depth almost exclusively on portfolio proof artifacts; keep informational surfaces flat.

## Shapes

Shape language is primarily rectilinear with sharp action edges and selective softening. Buttons and most controls use square corners (`0` radius), while project thumbnails use a minimal rounding (`0.25rem`) to soften media edges without changing the technical tone. Section silhouettes introduce large-scale diagonals through clip paths on about/contact, then flatten under narrower breakpoints to preserve clarity and avoid visual noise.

## Components

**Buttons:** Gradient-framed hero/action buttons use pseudo-element fill expansion on hover, with white text reveal on darkening backgrounds. Resume/contact buttons invert this pattern on dark surfaces with white outlines and white fill-hover transitions.

**Section Titles:** Uppercase, heavy headline text provides clear anchors between portfolio sections and keeps scan order obvious.

**Project Cards:** Two-column desktop composition (text + media) collapses to a vertical stack on smaller screens. The media thumbnail is the principal interaction focal point with tilt + shadow escalation on hover.

**Reveal Wrappers:** Entry motion uses directional reveal variants (up/left/right) with per-instance delay via `--reveal-delay`; reduced-motion mode fully disables transition and transforms.

**Social and Utility Controls:** Footer social links and back-to-top controls are icon-only circular hit areas (`5rem` links) with restrained upward hover shift (`translateY(-2px)`).

## Do's and Don'ts

### Do:

- **Do** keep gradient treatments concentrated in hero text, hero/action button framing, and section transitions.
- **Do** preserve the one-page section order and strong section title rhythm for fast scanning.
- **Do** keep body copy at the established readable scale (`1.6rem`) and maintain high contrast against background surfaces.
- **Do** keep depth selective, with strongest lift reserved for project media interactions.
- **Do** keep reduced-motion behavior intact by allowing reveal content to appear without animation.

### Don't:

- **Don't** introduce broad shadow systems across text/content regions that flatten the proof hierarchy.
- **Don't** replace the blue/teal gradient identity with unrelated accent families.
- **Don't** round all components globally; preserve mostly square edges with only slight media rounding.
- **Don't** hide contact actions behind additional navigation layers or interaction steps.
- **Don't** add dense visual ornament that competes with project evidence and direct contact intent.
