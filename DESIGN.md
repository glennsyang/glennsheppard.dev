---
name: Glenn Sheppard Portfolio
description: Experimental showcase portfolio with proof-first structure and a bold abstract hero world.
colors:
  primary: "#0f766e"
  secondary: "#134e4a"
  accent: "#f97316"
  ink: "#10211f"
  slate: "#2d4744"
  muted: "#4f6966"
  surface: "#f1fbf9"
  line: "#cde9e4"
  dark: "#0b1f1d"
typography:
  display:
    fontFamily: "Manrope, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2.8rem, 7.6vw, 5.8rem)"
    fontWeight: 800
    lineHeight: "1.05"
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Manrope, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2.2rem, 3.2vw, 3.2rem)"
    fontWeight: 800
    lineHeight: "1.05"
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Manrope, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.02rem"
    fontWeight: 500
    lineHeight: "1.7"
rounded:
  pill: "999px"
  card: "1rem"
  frame: "1.4rem"
components:
  hero-graphic:
    rounded: "{rounded.frame}"
    border: "1px solid {colors.line}"
    background: "abstract layered radial+linear composition"
  project-card:
    rounded: "1.2rem"
    border: "1px solid {colors.line}"
    shadow: "0 18px 34px rgba(11, 18, 32, 0.08), 0 2px 6px rgba(11, 18, 32, 0.05)"
  cta-primary:
    rounded: "{rounded.pill}"
    background: "linear-gradient(135deg, {colors.primary} 0%, {colors.accent} 100%)"
---

# Design System: Experimental Proof Gallery

## Overview

The page remains one-scroll and proof-first, but the hero now uses an abstract graphic field instead of a featured project card. The tone is adventurous: saturated teal and ember-orange signals, high-contrast type, and assertive composition.

## Rules

- Keep all factual project/about/contact content truthful and direct.
- Hero emphasis comes from typography + abstract composition, not a right-side project card.
- Preserve quick conversion actions (projects + contact) above the fold.
- Use saturated color as deliberate signal, not background noise.

## Layout

- Hero: split composition on desktop (statement + abstract world), stacked on mobile.
- About/Projects: framed proof surfaces on light ground for readability.
- Contact/Footer: dark anchor surfaces for closure and action.

## Motion

Reveal motion remains on supporting sections; hero content is immediately visible.
