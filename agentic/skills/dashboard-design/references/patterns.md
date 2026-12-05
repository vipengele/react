# Patterns

Each pattern: what it is for, how to build it from Vipengele, and the trap. "Gap" means no library
component exists; apply the call in [extending-the-library.md](extending-the-library.md).

## KPI strip

For the 3–7 headline numbers. One row of `StatTile`s in a `Grid`: eyebrow label, value, a
supporting line holding the unit or baseline ("vs last week"), a `Sparkline` in `visual`. Explain a
number in a `Tooltip`, never a sub-line; a row of sub-lines reads as a paragraph. Status tones need
a `toneLabel`, which gives screen readers the tone the glyph shows.

- Tiles that pick the metric a main chart shows are a selectable group (buttons with
  `aria-pressed`, a soft tinted fill and ring for the selected one). `StatTile` is static: wrap it
  or compose a selectable tile locally. If a second dashboard would want it, that is a library gap.
- Trap: a sparkline must draw the same window as the main chart, or every tile becomes a flat line
  with a spike.
- Trap: a partial period against a full one as a red delta. Show the comparison neutrally until the
  period closes.

## Delta

`▲ 13%` with a baseline word. Colour by meaning, not direction. `Badge` or `Tag` carries it; add the
arrow glyph so colour is never alone. Small base → "was 1". Never repeat a tile's delta elsewhere.
A dedicated delta component is a library candidate if you find yourself writing the rules twice.

## Main chart

`LineChart` for a trend, `AreaChart` for a volume, `StackedBarChart` for composition per bucket.

- One metric at a time in one series role; previous period as a `neutral` series behind it.
- 4–5 round y ticks, 5–7 x ticks, formatters from the locale.
- Use `referenceLines` for a target or threshold, `markers` for launches and incidents, `gaps` for
  known-missing ranges.
- Drive loading, empty and error through the chart's `status` and `messages`; do not overlay your
  own.
- Six series at most; fold the rest into "Other".
- Tooltip: the period, then a value per series with the previous value and change when comparing.

## Ranked breakdown list

Sources, pages, countries, models: "what is on top, and by how much". A `Table`/`DataTable` or a
list of rows: icon or `Avatar`, name (truncate), value (tabular, right), share (muted, fixed
width), and a slim share bar along the row's bottom edge. The row is a link or button if it drills
through. Fold the long tail into "Other". The share bar is a **gap** worth upstreaming (generic: a
value, a max, a tone).

## Target tile and bullet graph

A metric with a goal: the value, "of <target>", and what is left ("$11,770 to go"), with a bar that
fills toward the target and a tick at the warning threshold. For bad-is-high metrics the threshold
marker matters more than the fill. `Progress` covers a plain fill; a **bullet graph** (value vs
target vs qualitative ranges) is a **gap**: generic, small SVG, `react-ui`. Trap: a target tile with
no target set shows the plain value, never a fake 0%.

## Heatmap and cohort grid

Colour intensity on a matrix where position is taken by the grid (clients × days, cohort × week).
One hue, intensity toward the problem, a legend, cell values in the tooltip and as accessible
names. Keep every column at phone width (fewer columns or a horizontal scroll inside the card).
**Gap**; a generic grid-of-cells control belongs in `react-ui`, with the metric mapping local.

## Funnel, uptime bars, trace waterfall

Funnel: steps as lengths on one axis with the step-to-step rate. Uptime: one row of daily marks per
service, colour only on bad days. Waterfall: spans as bars on a shared time axis, the failing span
the only warm one. All **gaps** with generic shapes; the domain wrappers (which service, which
trace) stay local.

## Filters and range

`DateRangeField` for custom ranges, a `SegmentedControl` for presets (7d / 30d / 90d) in a
`Toolbar`. Filters are controls, not sentences. The active range and comparison period are visible
on the screen at all times. Segmented tabs shrink and truncate on phones; they do not scroll.

## Attention and actions

A problem is flagged where it appears (a warm cell, a status `Badge`, a row tint) with its action
beside it (`Button`, `Menu`). One to three attention items across the top at most, each a noun, a
number and an action; two or more, since one lonely card reads as a leftover. Bulk actions: ticked
`DataTable` rows bring up a floating bar. Detail on demand opens in a `Drawer` beside the list so
the reader keeps their place.

## States

Design every one; a panel seen only with data is unfinished.

| State | Build with | Rule |
| --- | --- | --- |
| Loading | `Skeleton` shaped like the final content | No layout shift when data arrives |
| Stale | Old data stays; a quiet "updated" indicator | Never blank a chart while refetching |
| Error | `StatePanel` with a retry `Button` | Say what failed in a word or two |
| Empty | `StatePanel` with the one next action | The only place a sentence is welcome |
| Tiny data | Real marks, no insight | A base under ~5 does not show a percentage change |
| Sample data | A visible "Sample" `Tag` | Never present sample numbers as real |
