# QA pass

Run it before showing anyone, and before every UI commit. Look at every screenshot (open the PNG
with the Read tool); reading the code is not seeing the screen.

## 1. Known totals (numbers before pixels)

Screenshots catch broken layouts, not three components agreeing on the same wrong number.

1. Seed the fixed fixture from step 1 of the build. Work out the expected answers outside the
   dashboard's code (by hand or a script that does not import its selectors): period total,
   previous total and delta, the peak, the top row of each ranked list and its share.
2. Check each component against them by reading what it renders: the `StatTile` value and delta, the
   chart's series summed over the range against the tile total, ranked rows (plus "Other") summing
   to the total, and every tooltip that repeats a number.
3. Make it a test that fails on a mismatch (Playwright or unit tests on the selector feeding each
   component). Rerun after any change to queries, ranges, time zones or rounding.

## 2. Words audit

Count the sentences on the rendered screen outside tooltips and empty states. The target is zero;
each remaining one needs a written reason.

## 3. Salience test

Look at the full screenshot for one second, or blur it. The eye lands on the screen's answer or the
problem first; every problem from the fixture is visible without hovering and is the most salient
mark in its card; healthy data is calm.

## 4. Screenshots

Drive the real app (or its Storybook) in a browser. Capture, at **1440**, **3440** and **375**
wide: light and dark mode (set the app's own mode; `ThemeToggle` or `useColorMode`), a tooltip open,
a selected tile, the range picker open, an empty state, a loading state, an error state. Crop to a
component to judge detail; full page to judge balance. Verify by measurement when unsure:
`getComputedStyle(el).gridTemplateColumns`, and on phones
`document.documentElement.scrollWidth === innerWidth`.

## 5. Real data and accessibility

- Run on a real messy dataset as well as the fixture: zero days, one huge outlier, an empty week,
  the longest names, a long locale. Marks still read and nothing overflows.
- Colour-blindness: emulate deuteranopia, protanopia and achromatopsia in browser devtools; every
  problem stays findable, and series stay distinct by shape or position.
- Keyboard through the filters, tiles, chart and table: focus is visible, order is sensible, every
  value is read context first.
- Reduced motion on: nothing the reader needs depends on movement.

## 6. Smell table

| Smell | Fix |
| --- | --- |
| Two answers to one question (tile and chart disagree) | One selector feeds both |
| Sentences under numbers | Tooltip, or a flag on the data |
| Rainbow of unrelated hues | One accent per entity, status roles only for status |
| A card half empty | Restructure or pair with a short neighbour |
| Red delta on a lower-is-better metric that fell | Flip the meaning |
| A chart that blanks while refetching | Keep stale data, show a quiet indicator |
| Hard-coded hex or inline colour | A `--vpg-*` token read, or a chart role |
| A custom control that ignores dark mode | Read tokens bare; test both modes |

## 7. If you built a control for the library

Also run the library's own gates: the package's tests, type-check, lint and format, the story
rendered in both colour modes, and the `bundle-check` / `api-check` for the package. The story ships
in the same PR.
