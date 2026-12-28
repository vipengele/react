# Vipengele React

The `vipengele/react` repo: one repo per language, holding **projects** — each a self-contained
pnpm workspace under `source/<project>/` (ADR-0015); each package has its own version (ADR-0056). See
`CONTEXT.md` for the project's glossary (Project, vpg, Seed, Theme, ThemeProvider, ColorMode,
Slice) before naming things.

Names people read spell `vipengele` out (`@vipengele/react-ui`); identifiers in code, CSS and
markup carry the short prefix `vpg` (`--vpg-*`, `.vpg-*`, `data-vpg-mode`) — ADR-0014.

## Layout

- `source/<project>/` — one pnpm workspace per project, with its own `pnpm-workspace.yaml`,
  lockfile, `turbo.json`, `tsconfig.base.json` and `biome.json`. A cross-project dependency is a
  published range, never `workspace:*`.
- `source/react-ui/` — the themeable React component library and its Storybook:
  - `packages/tokens` — `@vipengele/react-tokens`: seed-and-derive theming (`createTheme`, `ThemeProvider`). Own `AGENTS.md`.
  - `packages/icons` — `@vipengele/react-icons`: curated, tree-shakable `lucide-react` re-exports plus `Icon`. Own `AGENTS.md`.
  - `packages/ui` — `@vipengele/react-ui`: themeable React components. Own `AGENTS.md`.
  - `packages/telemetry` — `@vipengele/react-telemetry`: non-visual React primitives (`ScopeProvider`, `useScope`). Own `AGENTS.md`.
  - `packages/react` — `@vipengele/react`: the `<Vipengele>` wrapper provider mounting the theme, locale and telemetry providers. Own `AGENTS.md`.
  - `packages/brand` — `@vipengele/brand`: brand assets (SVG source outlined to `assets/dist`, built via `pnpm brand-png`).
  - `apps/storybook` — Vite-based Storybook demonstrating the packages above. Own `AGENTS.md`.
- `source/react-charts/` — themeable chart components wrapping Recharts and their Storybook, a
  separate project with its own workspace and lockfile. It
  consumes `@vipengele/react-tokens` as a published range:
  - `packages/charts` — `@vipengele/react-charts`: themeable chart components wrapping Recharts. Own `AGENTS.md`.
  - `apps/storybook` — Vite-based Storybook demonstrating the charts (`private`; depends on the published `@vipengele/react-tokens`, not on react-ui).
- `.github/actions/changed-projects` — the projects a change affects; CI builds only those.
- `.github-pages/` — the shell of the Pages site; each project contributes a subdirectory.
- `docs/adr/` — architecture decision records. Read before revisiting a decision recorded there.
- `docs/THREAT_MODEL.md`, `docs/ARCHITECTURE.md` and `DESIGN.md` — the trust rules, the module
  boundaries and the visual design system. Read the one your change touches first.
- `docs/release-notes/` — the notes of the releases made before toleo (ADR-0056). A release since is
  in the package's `CHANGELOG.md`, which toleo writes.

## Commands (run from `source/<project>`)

```bash
pnpm build          # turbo run build — builds every workspace in dependency order
pnpm type-check      # turbo run type-check
pnpm test            # turbo run test — vitest with v8 coverage, gated by lydite
pnpm lint            # biome lint . --error-on-warnings
pnpm format:check    # biome format .
pnpm build:pages     # the project's contribution to the Pages site, into pages-dist/
```

Per-package scripts (`build`, `type-check`, `test`) exist under each `packages/*` and
`apps/*` and are what `turbo` invokes; the project's `turbo.json` declares the task graph
(`^build` before `build`, `test` depends on `^build` and `build`).

## Workspace and dependency policy

- Workspace membership: the project's `pnpm-workspace.yaml` (`packages/*`, `apps/*`).
- `@vipengele/*` packages publish to the public npm registry and resolve from it like every
  other dependency; installing and building need no token.
- A project's `pnpm-workspace.yaml` enforces `minimumReleaseAge`, `trustPolicy: no-downgrade`, and
  `blockExoticSubdeps: true` for supply-chain hygiene, plus `overrides` for specific
  provenance-driven pins (see the comments in that file before touching `overrides`).
- New dependencies with a postinstall script need an entry in the project's `pnpm-workspace.yaml`
  `allowBuilds`, or pnpm silently skips the script.

## CI

- `.github/actions/changed-projects` lists the `source/` projects a diff touches. A change to a
  shared CI file (`ci-*.yml`, that action, `.lydite/`) selects every project; a change that
  touches no project (docs, agentic instructions) selects none and the stages skip.
- `.github/workflows/ci-preflight.yml` skips the build and test stages when no project is affected.
- `.github/workflows/ci-build.yml` (`workflow_call`, invoked by `ci-orchestration.yml`) runs, per
  affected project, `pnpm lint` and `pnpm format:check`, then `pnpm build`, verifies
  `packages/brand/assets/dist` is up to date with its sources, then `pnpm type-check`.
- `.github/workflows/ci-test.yml` (`workflow_call`, invoked by `ci-orchestration.yml`) installs,
  per affected project that has a workspace package depending on playwright, the Chromium engine
  its browser Vitest project drives, then runs `pnpm test` per affected project. The `lydite` stage gates coverage separately,
  running each `.lydite/components.yml` component's suite itself; linting is Biome, not ESLint
  (see `docs/adr/0010-biome-owns-formatting.md` for why).

## Release

Every published package is released by toleo on its own version (ADR-0056), and merging the release
pull request `toleo release` opens is the release. Nobody pushes a tag. The `release` skill walks the
whole sequence.

- `.toleo.yaml` lists the packages. `toleo repo sync` renders `.github/workflows/toleo.yml` and
  `.github/actions/toleo` from it, so run it after changing the list or a dependency between packages.
- `toleo-build.yml` holds no credentials and hands `dist/` on as an artifact; `toleo-ship.yml` holds
  the OIDC token and publishes with provenance through npm trusted publishing. Publishing is
  idempotent, so a re-run finishes a partial release rather than failing on what already landed.
- A pull request title is a Conventional Commit, and it is the changelog line and the version bump of
  every package the change touches.
- A brand-new package name must be created by a one-time manual publish with a token before a
  trusted publisher can be enrolled on it: npm only enrols one on a name the registry holds.

## Pages

`https://vipengele.github.io/react/<project>/` — the `.github-pages/` shell plus each project's
`pnpm build:pages` output, built at the **newest release** of any of its packages, so the site shows
what is installable rather than what is merged. `pages-deploy.yml` runs when a release succeeds
(and on `workflow_dispatch`) and rebuilds every project, because a Pages deployment replaces the
whole site.

## React version floor

Components in this design system render React 19 and rely on `<style href precedence>` for
stylesheet injection (see `source/react-ui/packages/tokens/src/ThemeProvider.tsx`). React 19 and React DOM 19
are peer dependencies of every package that renders React — this excludes consumers still on
React 18.
