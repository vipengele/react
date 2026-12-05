# Design principles

The perception behind the rules in `SKILL.md`. Reach for this when choosing how to draw a number,
how to colour it, or why a screen fails the first-glance test. Distilled, in our own words, from
Stephen Few, Edward Tufte, Cole Nussbaumer Knaflic, Cleveland & McGill and the WCAG, via the MIT
[dashboard-design skill](https://github.com/abdiraimov-otabek/dashboard-design-skill).

## The reader's sequence

A dashboard is a monitoring tool. The reader moves overview → what needs attention → closer look →
act. A screen that shows everything with equal weight passes step one and fails step two. The
action sits one click from the problem, so the dashboard is a launch pad, not a report to read and
then go elsewhere.

## Encoding ladder: how to draw a number

People judge some visual properties accurately and others badly. Pick the highest rung that fits.

| Rung | Encoding | Use for |
| --- | --- | --- |
| 1 | Position on a common scale | Lines, dots, bars on one axis: trends, comparisons |
| 2 | Length | Bars, bullet graphs, share bars |
| 3 | Colour intensity, one hue | Matrices only: a heatmap, where position is taken by the grid |
| 4 | Area, angle | Almost never; a donut only for one overwhelmingly dominant share |
| — | Hue | Categories, never magnitude |

Off the ladder: radial gauges and dials, 3D, and treemaps on a monitoring screen.

Choose the mark with real, messy data, not a tidy sample: lines between alternating zeros zigzag
and hide values, while bars keep zeros readable.

**Axes.** A fixed range when bounds are known (0–100% for a rate), so full and empty read at a
glance; a dynamic range when there is no natural maximum. Bars start at zero; a line may not. About
four gridlines at round values. A glanceable preview (sparkline, card thumbnail) has no gridlines or
labels at all.

## Attention is preattentive

Colour, size, position, length and enclosure are processed before reading starts. Spend them on the
one thing per region that needs attention. One saturated mark in a grey field is found instantly;
ten are a search. **Salience test:** where does the eye land first? It must land on the screen's
answer or on the problem, never on a logo, a decoration or a healthy number.

## Colour

1. Add colour for a purpose only: to highlight, group or encode.
2. Different colours mean different things. Bars that differ only by name share one colour.
3. Three intensities with three jobs: pale for non-data and de-emphasis (grids, tracks, other
   series), mid for ordinary data, saturated for what needs attention.
4. Intensity grows toward the problem, never toward "good".
5. Red and green never carry meaning alone: pair with a glyph, a word or a position (colour-blind
   readers are about 1 in 12 men).
6. Text and marks meet contrast: 4.5:1 for text, 3:1 for graphical marks, on every surface.

With Vipengele: `chart-1..6` for categorical series, the status roles (`success`, `warning`,
`danger`, `info`) for status, `neutral` for secondary series, `--vpg-ink-muted` for de-emphasis.
Previous periods and unselected series are neutral. The accent is one hue per entity (people vs
money); do not give every card its own.

## Numbers

- Tabular or monospace figures, right-aligned in columns. `StatTile` already sets its value in the
  monospace face.
- As precise as the decision needs: 5.2M on a card, exact in the tooltip. Compact on axes.
- Compact values truncate, never round up (999,999 is 999.9K, not 1M). `<0.1%` below 0.1%. `—` for
  no data.
- Format with the locale, not by hand (`useLocale` / `Intl`), so separators and currency follow the
  user.

## Comparison and context

Every headline number answers "compared to what?" with one baseline: previous period over the same
elapsed time, a target, a normal range or history.

- The previous period is a neutral or dashed line behind the current one; an unfinished period is
  drawn dashed. Never compare a partial period with a full one as a red delta.
- Deltas are coloured by meaning: lower-is-better metrics (cost, latency, churn) flip; neutral ones
  (spend, volume) stay grey.
- A base under ~5 reads "was 1" in grey, never −100%. Beyond ±999% show a capped form.
- A goal beside the number: value, goal and what is left on one tile.
- Say it once: a number shown twice agrees, and appears once as a claim.

## Wordless

Zero sentences outside tooltips and empty states. Allowed: names, numbers, units, a one- or
two-word baseline ("vs Sep"), legend labels, button verbs, one- or two-word status chips. A KPI
sub-line that explains the number becomes the tile's tooltip; a row of insight sentences becomes a
flag on the data with its action beside it.

## Motion

Every movement does one of three jobs: show what you point at, show that a value changed, show
where something went. Anything else is noise on a screen people monitor.

- The first glance never waits: numbers and charts are final on load.
- Morph, don't redraw: a filter change moves marks from old to new values.
- Nothing loops on a settled screen.
- No overshoot or bounce on data; a bar that overshoots shows a wrong number for a moment.
- Reduced motion turns movement into instant or a short fade. Use `--vpg-duration-*` and
  `--vpg-ease-*`, which already honour the preference.

## Density and layout

- Cards in a row hold similar amounts of content; a half-empty card reads as broken. Restructure
  before stretching.
- A monitoring screen fits its KPI strip and problem view above the fold at 1440 × 900.
- Width grows with the screen: more columns, never a narrow column floating in white space.
- On phones: no horizontal page scroll, charts that let a vertical swipe scroll the page, rows that
  fold (drop decorations, move facts to a second line) before they truncate.
