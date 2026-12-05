---
name: dashboard-design
description: >-
  Design and build honest, calm dashboards (analytics, revenue, ops, usage, admin, any data-heavy
  screen) with the Vipengele React design system: `@vipengele/react-ui` components, `react-charts`,
  `react-tokens` theming. Covers choosing the screen's question, picking a form for each number,
  layout, states, QA, and critiquing an existing dashboard. Vipengele is the starting palette, not
  a ceiling: when a dashboard needs a control the library lacks, this skill decides whether it
  belongs in the library (generic and reusable, so it is built in vipengele/react) or in the
  dashboard project (domain-specific). Use whenever the user mentions a dashboard, KPI cards,
  metrics page, stats screen, charts page, admin overview or monitoring view, even if they never
  say "dashboard design".
---

# Dashboard design with Vipengele

A dashboard answers **one question per screen at first glance**, shows what needs attention, and
puts the action one click from the problem. Every element answers the question, flags a problem, or
gets out of the way. The design method below is distilled from the MIT-licensed
[dashboard-design skill](https://github.com/abdiraimov-otabek/dashboard-design-skill) and mapped
onto Vipengele's components and tokens.

## Vipengele is the toolbox, not the boundary

Start from what the library ships ([references/library-map.md](references/library-map.md)): a
dashboard built from existing components inherits theming, colour modes, accessibility and tests for
free. But the design leads and the library follows. When the right form for a number has no
component, do not bend the design to fit a component that is nearly right, and do not hand-roll a
one-off that quietly duplicates a library concern. Decide where the new control lives, using
[references/extending-the-library.md](references/extending-the-library.md):

- **Generic and reusable** (it knows nothing about this product's data or vocabulary, and a second
  dashboard would plausibly want it) → it belongs in `vipengele/react`.
- **Specific to this product** (domain names, business rules, data fetching, one screen's
  composition) → it stays in the dashboard project, built *from* library parts.
- **Both** (a generic primitive plus a domain wrapper) → split it: primitive upstream, wrapper local.

Make this call explicitly, once per new control, and say the reasoning in one or two lines. A
dashboard project that keeps re-inventing generic controls drifts from the design system; a library
that absorbs every product quirk stops being one.

## Build or redesign

1. **Name the question.** Start from the closest playbook in
   [references/playbooks.md](references/playbooks.md), then write: the screen's one question, the 3–6
   numbers that answer it, the problem rules as numbers ("error rate above 2%"), and the action for
   each problem. Seed a small fixed fixture that triggers every problem and write the expected
   answers now, before any UI. Done when the four lists, the fixture and the expected answers exist.
2. **Pick a form for each number** from the encoding ladder in
   [references/design-principles.md](references/design-principles.md): position or length for
   quantity, a sparkline for history, a bullet graph against a target, a heatmap only for a grid.
   Done when every number has a form and a one-line reason.
3. **Map each form to a component** with [references/patterns.md](references/patterns.md) and
   [references/library-map.md](references/library-map.md). Mark each as *library has it*,
   *library composes it*, or *gap*. Resolve every gap with the library-or-project call above before
   building. Done when no form is left unmapped.
4. **Pick a layout.** For a new screen, propose two layouts with one line each and let the user
   choose. Hierarchy: header (title, range, filter) → KPI strip → the main view where the answer or
   the problems show → breakdowns → detail lists. Most important top-left; a monitoring screen's
   KPIs and problem view fit above the fold at 1440 × 900. Compose with `Stack`, `Inline`, `Grid`,
   `Center` and `Card`; never raw pixel gaps (they take token names).
5. **Theme, don't style.** Mount `<Vipengele>` once, tune the `createTheme` seed (accent, status
   colours, radius, fonts) rather than hand-picking colours, and read `--vpg-*` tokens for anything
   custom. Both colour modes must work without a per-mode override.
6. **Build, then design every state**: loading (`Skeleton`), stale, error and empty (`StatePanel`),
   tiny data, partial period. Done when each panel has been seen in each state.
7. **Run the QA pass** in [references/qa.md](references/qa.md): known totals first, then the words
   audit, the salience test, then screenshots in both colour modes at three widths. Done when the
   numbers match, the eye lands on the problem, and every check passes on screenshots you looked at.

## Critique ("is this a good dashboard?")

Look at the screen, then answer in this order: a one-line verdict; two to four things that work;
issues ranked by harm — **honesty** (numbers that disagree, misleading deltas or sparklines) →
**salience** (does the eye land on what needs action?) → **hierarchy** → **text** (sentences that
should be a shape or a tooltip) → **component smells** → polish. Each issue names the element, what
the reader sees, and the fix. Offer to fix them in one pass.

## Rules that apply everywhere

- **Quiet until something is wrong.** Neutral tones and one accent for healthy data; the warning and
  danger roles only on what needs attention. Red and green never carry meaning alone (add a glyph or
  a word; `StatTile` with a `toneLabel` does this).
- **Colour follows meaning, not decoration.** Series use the chart roles (`chart-1..6`) for
  categories and the status roles for status; magnitude is never encoded by hue.
- **Context beside every number**: compared to what? One baseline: previous period, target, normal
  range. A lower-is-better metric (cost, churn, latency) flips which direction is good.
- **Honest numbers.** The same number agrees everywhere it appears; estimates are labelled; a tiny
  base never shouts (say "was 1", not −100%); no data is `—`, never a fake 0; compact figures
  truncate, never round up.
- **Wordless.** Names, numbers, units and one- or two-word baselines on screen; explanations live in
  tooltips. Sentences belong in empty states.
- **Numbers are final on load.** No count-up, no bars growing from zero. Animate only changes after
  load (a filter, live data), and respect reduced motion; Vipengele's duration tokens already do.
- **Accessible by default.** Every chart and sparkline has a text equivalent; keyboard reaches every
  control; focus is visible. Library components do this for you, so a custom one must match.
- **Library conventions bind anything that might go upstream**: read `--vpg-*` tokens bare (no
  literal fallbacks), never assign theme properties inline, styles live in the component, and a
  story ships with it. See [references/extending-the-library.md](references/extending-the-library.md).

## Where things live

| You need | Where |
| --- | --- |
| Which component exists, its props | [references/library-map.md](references/library-map.md) then the package `README.md` and the Storybook story |
| Which form, which colour, which scale | [references/design-principles.md](references/design-principles.md) |
| A KPI strip, ranked list, target tile, heatmap, states | [references/patterns.md](references/patterns.md) |
| A first draft of the screen for a dashboard type | [references/playbooks.md](references/playbooks.md) |
| Whether a new control goes upstream | [references/extending-the-library.md](references/extending-the-library.md) |
| Checking the work | [references/qa.md](references/qa.md) |

When the library docs and this skill disagree about a prop or a token, the library wins: read the
package's `README.md` and the component's source before using an API from memory.
