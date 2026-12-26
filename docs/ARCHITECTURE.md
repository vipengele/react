# Architecture

Read this before moving a module boundary, adding a dependency between packages or adding a package.
Terms in bold are defined in [CONTEXT.md](../CONTEXT.md), and the reasons are in [adr/](adr/).

## Overview

This repository holds the React side of the vipengele design system: themeable components, charts, and
the providers they read. A consumer picks a few **Seed** values; `createTheme` expands them into a
**Theme** of CSS custom properties; `ThemeProvider` puts those on one element; and every component
styles itself by reading them. Theme values never travel through JavaScript.

Code is grouped into **Project**s under `source/`. Each is its own pnpm workspace, and its packages share
one version and one release tag (ADR-0015).

## Code map

```mermaid
flowchart TD
  react["@vipengele/react"] --> tokens["@vipengele/react-tokens"]
  react --> telemetry["@vipengele/react-telemetry"]
  ui["@vipengele/react-ui"] --> tokens
  ui --> telemetry
  ui --> icons["@vipengele/react-icons"]
  charts["@vipengele/react-charts"] -->|published range| tokens
```

| Where | Purpose | Depends on |
|---|---|---|
| `source/react-ui/packages/tokens` | `createTheme`, `ThemeProvider`, the base stylesheet, `LocaleProvider` | `@vipengele/ts` |
| `source/react-ui/packages/telemetry` | `ScopeProvider` and `useScope`; draws nothing | `@vipengele/ts` |
| `source/react-ui/packages/icons` | a chosen set of `lucide-react` icons and the `Icon` wrapper | `lucide-react` |
| `source/react-ui/packages/ui` | the components, one directory each; shared code in `src/internal/` | the three above, `@vipengele/ts`, floating-ui, TanStack Table and Virtual |
| `source/react-ui/packages/react` | `<Vipengele>`, which mounts the three providers | `tokens`, `telemetry`, `@vipengele/ts` |
| `source/react-charts/packages/charts` | the chart components | `tokens` as a published range, Recharts |
| `source/<project>/apps/storybook` | the stories and the documentation site; never published | the project's packages |

React and React DOM 19 are peer dependencies of every package. `tokens` and `telemetry` are peers of
`ui` and `react`, so an application holds one copy of each.

Outside `source/`: `.github-pages/` is the shell of the documentation site, `agentic/skills/` holds
guidance for agents that build with the library, and `scripts/` holds repository checks.

## Invariants

Theming:

- **Invariant:** a component reads theme values only through `--vpg-*` custom properties. No hook or
  context exposes a theme, a seed or a token. (ADR-0001)
- **Invariant:** a property whose value depends on the colour mode or on reduced motion is assigned by
  the base stylesheet, never inline. `createTheme` throws when an override names one. (ADR-0007)
- **Invariant:** a `var(--vpg-*)` read in `ui` or `charts` carries no fallback value. (ADR-0009,
  `no-fallback-var-reads.test.ts` in both packages)
- **Invariant:** a layout primitive takes token names for lengths, never a measurement. (ADR-0019)

Package boundaries:

- **Invariant:** a dependency between projects is a published range, never `workspace:*`. (ADR-0015)
- **Invariant:** `tokens` does not depend on `telemetry`, and no component requires `<Vipengele>`: one
  that works under it works under the separate providers. (ADRs 0036 and 0055)
- **Invariant:** no public type names the table engine or the charting library underneath.
  (`api-check/run.mjs` in `ui` and `charts`; ADRs 0041 and 0046)
- **Invariant:** importing one component bundles only that component. Exports are plain and named,
  packages declare no side effects, and styles are strings in a React `<style href precedence>`, never a
  `.css` import. (`bundle-check/run.mjs` in `icons`, `ui` and `charts`)
- **Invariant:** `src/internal/` in `ui` never imports from a component.
  (`source/react-ui/packages/ui/AGENTS.md`)

Behaviour:

- **Invariant:** an overlay finds its portal target through `useOverlayRoot`, never `document.body`. The
  toast region is the one exception, and it moves into the topmost open modal surface. (ADR-0024)
- **Invariant:** no component chooses a transport. One that needs data calls a function the application
  supplies, and starts it inside the enclosing telemetry scope. (ADR-0028 and
  `source/react-ui/packages/ui/.agents/rules/start-consumer-io-in-the-enclosing-scope.md`)
- **Invariant:** `Toast` is the only component with an imperative API. Another one needs its own ADR.
  (ADR-0032)
- **Invariant:** date and time components accept and emit only **Local value**s, which have no time zone.
  (ADR-0025)

Release:

- **Invariant:** the job that builds a release holds no publishing credential, and the job that publishes
  accepts only `dist/` in the artefact it is handed. (`.github/workflows/release.yml`)
- **Invariant:** a release is the merge of a `toleo` release pull request on `main`. This does not hold
  yet: a pushed tag starts the release, and [#352](https://github.com/vipengele/react/issues/352) tracks
  the change.

## Boundaries

The repository meets the outside at the npm registry (dependencies in, packages out), GitHub Pages (the
documentation site) and the application that renders the components. Who is trusted at each is in the
[threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Styling**: each component has a `.stylesheet.ts` beside it, and React removes duplicates by `href`.
- **Locale**: a component takes it from its `locale` prop, then the nearest `LocaleProvider`, then the
  runtime. Parsing and formatting come from `@vipengele/ts`.
- **Testing**: jsdom tests cover behaviour and accessibility wiring. Anything about layout, colour or
  motion needs a `*.browser.test.*` run in Chromium, because jsdom computes no styles.
- **Coverage**: every package holds 100%, apart from `ui` at 80%. (ADR-0048)
- **Stories**: a component and its stories ship in the same pull request.

## What this is not

- Not the brand: the logo and its rules live in `vipengele/brand`. (ADR-0016)
- Not an application framework: no routing, no data fetching and no stored state.
- Not a place for a consumer's own names: an application maps its names onto `--vpg-*` in its own
  stylesheet, and the library ships no mapping. (ADR-0054)
