---
version: alpha
name: Vipengele React
description: The default theme of the vipengele React design system. A consumer reseeds it.
colors:
  primary: "oklch(0.58 0.19 264)"
  on-primary: "oklch(1 0 264)"
  danger: "oklch(0.55 0.21 27)"
  on-danger: "oklch(1 0 27)"
  success: "oklch(0.52 0.14 150)"
  on-success: "oklch(1 0 150)"
  warning: "oklch(0.7 0.16 75)"
  on-warning: "oklch(0 0 75)"
  info: "oklch(0.55 0.13 240)"
  on-info: "oklch(1 0 240)"
  ink: "oklch(0.22 0.02 264)"
  surface: "oklch(0.99 0.003 264)"
typography:
  display:
    fontFamily: Poppins
    fontSize: 3rem
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: Poppins
    fontSize: 2.25rem
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: Poppins
    fontSize: 1.875rem
    lineHeight: 1.2
  h3:
    fontFamily: Poppins
    fontSize: 1.5rem
    lineHeight: 1.25
  h4:
    fontFamily: Poppins
    fontSize: 1.25rem
    lineHeight: 1.3
  body-lg:
    fontFamily: Poppins
    fontSize: 1.125rem
    lineHeight: 1.5
  body-md:
    fontFamily: Poppins
    fontSize: 1rem
    lineHeight: 1.5
  body-sm:
    fontFamily: Poppins
    fontSize: 0.875rem
    lineHeight: 1.5
  caption:
    fontFamily: Poppins
    fontSize: 0.75rem
    lineHeight: 1.4
spacing:
  space-1: 0.25rem
  space-2: 0.5rem
  space-3: 0.75rem
  space-4: 1rem
  space-5: 1.25rem
  space-6: 1.5rem
  space-7: 1.75rem
  space-8: 2rem
rounded:
  sm: 6px
  md: 8px
  lg: 12px
  full: 9999px
motion:
  fast:
    duration: 120ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  normal:
    duration: 200ms
    timingFunction: cubic-bezier(0, 0, 0.2, 1)
  slow:
    duration: 320ms
    timingFunction: cubic-bezier(0, 0, 0.2, 1)
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    height: 2rem
    padding: 0 1rem
  button-danger:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.on-danger}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    height: 2rem
    padding: 0 1rem
  field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    height: 2rem
    padding: 0 0.75rem
  card:
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  popover:
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  dialog:
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  tooltip:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
---

# Design

The visual design system of the `@vipengele` React packages. The values above are the default theme in
light mode, copied from `source/react-ui/packages/tokens/src/theme.ts`, which is the source of truth.
Terms such as **Seed**, **Density** and **Elevation** are defined in [CONTEXT.md](CONTEXT.md). The logo and
its rules belong to `vipengele/brand`.

## Overview

Everything derives from a few seeds: an accent, four status colours, an ink, a surface, one corner
radius and two font families. A consumer changes the seeds, and the hover, press, wash and dark values
follow.

## Colors

- **Primary** is the accent, `--vpg-accent`: main actions, links, selection and the focus ring.
- **Danger, success, warning and info** each name an outcome, never a hue or a brand. Toasts, stat
  tiles, sparklines and chart series use them; danger also marks destructive actions and errors.
- **Ink** is text. Muted text, subtle text and borders are the same ink at 68%, 45% and 16% opacity.
- **Surface** is the page. Raised, sunken, hover and press grounds are small lightness steps from it.
- Each `on-` colour is black or white, chosen from the lightness of the colour under it.

Every colour has a dark value derived from the light one. The mode is the user's preference, else the
host page's, else the operating system's. Chart series use six hues rotated from the accent and never the
accent itself, so a highlight stays distinct from a series.

The rule for the default theme is WCAG AA in both modes: 4.5:1 for text, 3:1 for icons and marks. Several of
today's default colours fall short, the primary button's label among them. They are tracked in
[#350](https://github.com/vipengele/react/issues/350).

## Typography

One family for the interface and a system monospace stack for figures such as a stat tile's value. Poppins is named first
and falls back to the system font; the packages do not ship or load the font file. Text inside a control
is `body-sm`; prose is `body-md`. `caption`, at 12px, is the smallest size.

## Layout

Spacing runs in steps of 4px, and every gap, padding and inset takes one. A default control is 32px high,
the smallest 24px and the largest 40px. Icons have their own scale, from 14px to 24px, and are not scaled
from the control. Density (`compact`, `regular`, `relaxed`) changes a table's cell padding and never its
text size.

## Elevation & Depth

Three shadows, each with a tight layer that anchors the surface and a wide one that carries the height.
All three are stronger in dark mode. Stacking order is separate and follows containment: sticky, drawer, popover,
listbox and menu, tooltip. A modal surface sits above all of them.

## Shapes

One radius seed gives the ladder: `sm` is 0.75 of it and `lg` is 1.5, so an outer corner and the field
inside it look related. `full` is for pills. Fields, option rows and tooltips take `sm`, and
buttons take the base step. An outer box takes `lg`: a card, a popover, a menu, a dropdown's list, a
dialog, a drawer (ADR-0012). Cards and pop-ups are drawn at the base step today, which is a defect tracked in
[#351](https://github.com/vipengele/react/issues/351).

## Motion & Micro-interaction

`fast` is for a state change under the pointer, `normal` for something entering or leaving, and `slow` for
a surface that crosses the screen. When the user asks for reduced motion, every duration drops to 0.01ms.

## Components

- A text field's border, focus ring, invalid state and disabled state are drawn by `FieldShell`, once. A
  control inside it adds none of them.
- `Dropdown` shows a chosen value; `Menu` holds actions.
- `SegmentedControl` sets a value; `Tabs` shows a panel.
- `Badge` is a static mark; `Tag` is one the user can remove.
- A disabled button stays visible, dimmed, with a `not-allowed` cursor.

## Do's and Don'ts

- Do change a theme through its seeds, not by overriding a derived colour.
- Do take every size, space, type, shadow and layer from a token. A container's own limit, such as a
  tooltip's maximum width, is the exception and stays a plain value in its stylesheet.
- Do pair one duration with one easing token in every transition.
- Do draw the focus ring at its token width and offset, in the accent's ring colour.
- Don't add a colour pair to the default theme below 4.5:1 for text or 3:1 for icons and marks.
- Don't give a token read a fallback value.
- Don't use the accent for an outcome, or a status colour for decoration.
- Don't let a scroll wheel change a number.
- Don't add a one-off token for a single component.
