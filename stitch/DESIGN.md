---
name: RelayRune Lite Design System
colors:
  surface: '#10131a'
  surface-dim: '#10131a'
  surface-bright: '#363940'
  surface-container-lowest: '#0b0e14'
  surface-container-low: '#191c22'
  surface-container: '#1d2026'
  surface-container-high: '#272a31'
  surface-container-highest: '#32353c'
  on-surface: '#e1e2eb'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e1e2eb'
  inverse-on-surface: '#2e3037'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#fface8'
  on-secondary: '#5e0053'
  secondary-container: '#ff24e4'
  on-secondary-container: '#520049'
  tertiary: '#fff6ed'
  on-tertiary: '#412d00'
  tertiary-container: '#ffd58c'
  on-tertiary-container: '#7e5900'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#ffd7f0'
  secondary-fixed-dim: '#fface8'
  on-secondary-fixed: '#3a0033'
  on-secondary-fixed-variant: '#840076'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#ffba20'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#10131a'
  on-background: '#e1e2eb'
  surface-variant: '#32353c'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.1'
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  body-base:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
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
  unit: 4px
  gutter: 12px
  margin-mobile: 16px
  margin-desktop: 32px
  panel-gap: 8px
---

## Brand & Style
The design system is built for a high-intensity, timing-based puzzle environment. The aesthetic draws from "Cyber-Arcade" movements—combining the deep voids of space with the high-energy flicker of neon instrumentation. 

The visual language balances **Dark-Mode Minimalism** with **Glassmorphism**. Surfaces are treated as holographic projections floating over a digital abyss, evoking a sense of precision, urgency, and technological sophistication. The emotional goal is to keep the player "in the zone," using high-contrast triggers to signal timing windows while maintaining a calm, translucent background to reduce visual fatigue.

## Colors
This design system utilizes a "Void & Volt" palette. 
- **Primary (Cyan):** Used for "Go" states, active paths, and successful timing windows.
- **Secondary (Magenta):** Reserved for hazards, critical energy levels, and rhythmic "Off-beats."
- **Tertiary (Amber):** Dedicated to warnings, UI hints, and collectible "Rune" resources.
- **Neutral (Space Black):** The #0B0E14 base provides the necessary canvas for neon elements to bloom without causing glare.

All interactive elements should utilize a `0px 0px 12px` glow using their respective hex code at 50% opacity to simulate light emission.

## Typography
The typographic hierarchy emphasizes technical precision. 
- **Headlines:** Use **Space Grotesk** for its geometric, futuristic apertures. Large titles should be set with tight tracking to feel like integrated hardware branding.
- **UI & Reading:** **Hanken Grotesk** provides a clean, neutral balance for instructions.
- **HUD & Stats:** **JetBrains Mono** is used for all numerical data and status labels to reinforce the "Lite" utility and developer-tool aesthetic of the game interface.

## Layout & Spacing
The layout follows a **Fixed Grid** model to ensure the timing puzzles remain consistent across devices. The playfield is prioritized, with HUD elements pushed to the extreme peripheries.

- **Tight Rhythm:** Spacing is based on a 4px baseline. Components are packed tightly (`panel-gap`) to maximize the central interaction zone.
- **Safe Zones:** A 16px margin is enforced on mobile to prevent accidental touches near screen edges.
- **HUD Alignment:** Top-left for status (Level/Health), top-right for resources (Runes), and bottom-center for primary timing actions.

## Elevation & Depth
Depth is created through **Glassmorphism** rather than traditional shadows. 
- **The HUD Layer:** Uses a `backdrop-filter: blur(12px)` with a 5% white tint. It should feel like a pane of reinforced glass floating 20px above the playfield.
- **Outlines:** Instead of drop shadows, use a 1px inner stroke of `rgba(255, 255, 255, 0.1)` and a 1px outer glow of the primary color to define boundaries.
- **The Playfield:** Exists at the lowest Z-index, treated as a matte black surface where only light-emitting objects (Runes/Players) have volume.

## Shapes
The shape language is "Technical-Soft." While the game feels high-tech, slight rounding (0.25rem) on panels and buttons prevents the UI from feeling overly aggressive or "Brutalist." 

Large containers like the score panel use `rounded-lg` (0.5rem), while the active timing "pips" or progress bar containers use the base `rounded` (0.25rem) to maintain a crisp, machined look.

## Components
- **Glowing Buttons:** Primary buttons use a solid Cyan (#00F2FF) background with black text. On hover or active state, they emit a pulsing 20px outer glow. Secondary buttons are "Ghost" style with a 1px Cyan stroke.
- **Progress Bars:** Backgrounds are 10% opacity white. The fill is a linear gradient from Cyan to Magenta. Include a "Scanline" animation (a subtle highlight moving across the fill) to indicate the game is active.
- **Status Panels:** Semi-transparent glass rectangles with a 1px border. Use **JetBrains Mono** for the content inside these panels for a data-heavy, "readout" feel.
- **Timing Pips:** Circular elements that pulse in scale (1.0 to 1.1x) in sync with the game's BPM (beats per minute).
- **Rune Chips:** Small, Amber-tinted glass capsules used to display collected currency or power-up status.