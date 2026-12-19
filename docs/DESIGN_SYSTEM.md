# Design System

> Last updated: 2026-12-19

This document records the design system that the antislop skills enforce for agent-generated UI. It is not a palette or a component library: it is a set of gates and dials that any UI must pass. The source of truth is `skills/swift-slop/SKILL.md`; `swift-a11y` audits against the accessibility baseline below.

## 1. Principles

- Purpose before technique: every visual decision must name what it serves (R-01, C-1).
- Liveliness is added, not assumed: removing slop leaves a void, so a design must be alive and specific, not just clean.
- No prescribed aesthetic: no default colors, fonts, or layouts. The system does not ban techniques (gradients, glass, badges), it rejects technique without purpose.

## 2. Design Tokens

The system defines no color, spacing, or typography tokens. Instead it defines three dials that a project's `DESIGN.md` or a design read sets explicitly:

| Dial | 1 (Calm) | 2 (Balanced) | 3 (Bold) | Answers |
|------|----------|--------------|----------|---------|
| ENERGY | Linear, GOV.UK | Stripe, Vercel | Awwwards, agency portfolio | How hard does the design say hello? |
| RHYTHM | Uniform grid, predictable | Consistent with a few breaks | Asymmetric, mixed compositions | How much do sections vary? |
| MOTION | Hover states only | Scroll-reveal, transitions | Parallax, pin, choreography | How much motion, and why? |

The anchors are taste references for judging a value, not things to imitate. When no direction exists, the honest default is ENERGY 1 / RHYTHM 1 / MOTION 1 and the work is labeled "draft without direction".

## 3. Composition Levers

- One focal point per screen: exactly one element is clearly the most important.
- Hierarchical contrast: size, weight, and color differentiated on purpose.
- Whitespace as structure: empty space separates and sets rhythm, not leftover.
- One deliberate accent: used sparingly at the key moment. Zero is sterile, everywhere is slop.
- Identity motif: one specific, repeated pattern or typographic voice that makes the design belong to the product.

## 4. Rule Tiers

| Tier | Meaning | Examples |
|------|---------|----------|
| Hard Gate | Absolute, no exceptions | R-02 no em dash, R-03 mobile responsiveness, R-17 real data and numbers, R-18 real testimonials, R-24 real navigation, R-25 contrast, R-26 working interactive elements, R-27 UI states, R-32 keyboard accessibility, R-35 verified delivery |
| Purpose-Gate | Technique allowed, written reason required | R-01 gradients, R-04 icons, R-06 typography, R-10 glassmorphism, R-12 shadow, R-13 glow, R-14 feature cards, R-19 animations |
| Quality Locks | Consistency requirements | R-15 CTA, R-21 dark mode, R-29 color palette, R-30 no cloning popular products, R-31 write the reason down |

## 5. Accessibility Baseline (WCAG 2.1 AA)

- Contrast: 4.5:1 for normal text, 3:1 for large text and UI components (R-25).
- Keyboard: full Tab, Enter, Escape navigation with a visible focus state (R-32).
- Semantics: native elements, accessible names, `aria-label` / `aria-labelledby`, `alt` on images, no ARIA that contradicts the native role (R-39).
- Motion: `prefers-reduced-motion` respected; no endless pulses or loops without pause (R-19).
- Document basics: `lang`, `<title>`, landmarks, and no blocked zoom (R-39).

## 6. States

Every interactive element needs empty, loading, and error states (R-27). A control that does nothing is a defect, not decoration (R-26, C-2). Content presented as fact must be real: statistics need a source, testimonials need real identities (R-17, R-18, R-36).

## 7. Craftsmanship Standard (C-1 to C-5)

- C-1 Intentionality: every visual and copy decision has an articulable reason.
- C-2 Functional Completeness: every interactive element works, or it does not exist.
- C-3 Content-Driven Composition: every section exists because the product's content needs it.
- C-4 Resilience: holds up in every state, every shipped theme, every breakpoint, and keyboard-only use.
- C-5 Evidence Over Claims: anything presented as fact is real and verifiable, or is not shown.

## 8. Delivery Gate

Before delivering UI, run the Delivery Gate from `swift-slop` and report PASS/FAIL with concrete evidence: no em dashes outside the carve-out, no broken mobile layout, no fabricated numbers or testimonials, working controls with a recorded click-through, and real direction or an honest "draft without direction" label. A report containing a FAIL must never ship. For a bounded edit a scoped report is allowed, but it must still cover every rule the edit touches.

## 9. Related Skills

- `swift-a11y` audits UI against the accessibility baseline and writes `docs/A11Y_AUDIT.md`.
- `swift-memory` keeps `DESIGN.md` and the `AGENTS.md` routing line live.
- `swift-commit` ensures the delivery gate is followed by verified delivery: checks must pass before the commit.
