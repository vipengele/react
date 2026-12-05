# When the library lacks a control

Vipengele covers the common controls, not every form a dashboard needs: bullet graphs, heatmaps,
funnels, cohort grids, ranked lists with share bars, uptime bars and trace waterfalls have no
component today. Missing is normal. The question is where the new control lives.

## The decision

Run these questions in order and stop at the first that settles it.

1. **Does it know the product's domain?** Names like `mrr`, `campaign`, `student`, business rules
   (a threshold that means "at risk"), or data fetching → **dashboard project.**
2. **Would a second, unrelated dashboard want it as is?** If you can describe it in one sentence
   without any product noun ("a bar showing a value against a target"), the answer is almost
   certainly yes → **library.**
3. **Can it be built from tokens and existing components alone?** A generic control that needs a
   new colour role, a new token or a new dependency is still library work, but it is bigger and the
   user should hear about the cost before you start (see Charts).
4. **Is it mostly composition of library parts for one screen?** (a "revenue overview" card made of
   `Card`, `StatTile`, `LineChart`) → **dashboard project.** Composition is not a component.

When a control is generic *inside* but domain-flavoured *outside*, split it: the primitive goes
upstream (`BulletGraph` takes `value`, `target`, `ranges`), the wrapper stays local
(`BudgetRunway` knows what a budget is and feeds it).

Signals it is *not* ready for the library even though it is generic-looking: only one consumer
exists and its shape is still being discovered, or the API would need props named after one
product's data. Keep it local, keep it liftable (below), and upstream it once a second use confirms
the shape.

Say the call and the reason in one or two lines to the user, then proceed. If the call is close,
recommend one option and say what would change your mind; do not hand back a survey.

## Which package

| The control is… | Home | Why |
| --- | --- | --- |
| A small SVG or HTML form with no axes, legend or zoom (bullet graph, share bar, uptime bar, heatmap grid, tick bar) | `@vipengele/react-ui` | Drawn directly so it reads the theme; the precedent is `Sparkline` (ADR-0053) |
| A chart with axes, tooltip, legend, zoom, built on Recharts | `@vipengele/react-charts` | Its own project, own release tag (ADR-0041) |
| A form field, picker, overlay or layout primitive | `@vipengele/react-ui` | |
| A new colour role or token | `@vipengele/react-tokens` | A chart needing one costs two releases: tokens first, then a range bump in charts |
| An icon | `@vipengele/react-icons` | Curated re-exports only |

## Building it

### In the vipengele/react repo

1. Read the target package's `AGENTS.md` and every file in its `.agents/rules/` before writing
   code; they are binding. Read `CONTEXT.md` for names (the prefix is `vpg`, written out as
   `vipengele` in prose and package names).
2. Follow a close sibling: one directory per component holding `Name.tsx`, `Name.stylesheet.ts`
   and `Name.test.tsx`, a plain named export in `src/index.ts` (never a namespace barrel), styles
   as an injected template string (never a `.css` import), role tokens read bare through `var()`
   with no literal fallback, and no theme property assigned inline.
3. Ship the **Storybook story in the same PR** (`source/react-ui/apps/storybook/src/*.stories.tsx`,
   or the react-charts Storybook for charts). A component merged without one is undemonstrated.
4. Update the package's `bundle-check` marker for a new component, and `api-check`'s expected
   exports for a new chart. Accessibility is part of done: a text equivalent for anything drawn,
   keyboard operation, visible focus.
5. Record a non-obvious placement or design decision as an ADR under `docs/adr/`. Commits and PR
   titles are Conventional Commits; follow the repo's git rules in its `CLAUDE.md`.
6. Verify in a real browser (Storybook), in both colour modes, not only in jsdom.

### From a dashboard project

The dashboard consumes released packages, never a path into the library's source. So:

1. **Tell the user** a generic control is missing and that you recommend it upstream. Opening an
   issue or PR on `vipengele/react` is outward-facing; confirm before doing it.
2. **Unblock the dashboard now** by building the control locally, written to be lifted out: its own
   folder, props with no product nouns, no imports from the app, styles reading only `--vpg-*`
   tokens, and a stand-in for a story. When the library release lands, swap the import and delete
   the local copy.
3. **Prepare the upstream change** by following the repo steps above (a clone or worktree of
   `vipengele/react`), or hand the user an issue body with the problem, the proposed props, and the
   fixture you used.

## What stays in the dashboard project

Screen composition, the question/number/problem definitions, data selectors and formatting of
domain values, domain wrappers around library primitives, thresholds and copy. Even there, build
from library parts and tokens so the screen follows the theme and colour mode; a local component
that hard-codes colours is the usual reason a dashboard looks foreign next to the rest of the app.
