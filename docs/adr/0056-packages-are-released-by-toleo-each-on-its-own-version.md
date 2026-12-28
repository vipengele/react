# Packages are released by toleo, each on its own version

Status: accepted. It replaces the release rules of
`0015-a-project-is-the-unit-of-release.md`: one version per project, and the tag a person pushes. A
project stays its own pnpm workspace, for the reasons that decision gives.

Every published package is released by [toleo](https://github.com/pedromvgomes/toleo).
`.toleo.yaml` lists each one as a module. `toleo release` works out the next versions from the
Conventional Commits, writes each package's `CHANGELOG.md` and version, and opens a release pull
request. Merging it is the release: `toleo.yml` builds, tags, publishes to npm and announces each
package, a package never before the siblings it depends on. The tag of a package is its directory and
version, `source/react-ui/packages/ui/v1.1.0`.

## The rules

- **toleo is the only release path.** Nobody pushes a tag, and there are no release notes files: a
  package's history is its `CHANGELOG.md`, which its GitHub Release quotes. `docs/release-notes/`
  keeps the notes of the releases made before this decision.
- **A sibling's release releases its dependents.** Inside a project a dependency is `workspace:*`,
  which pnpm packs as an exact pin, so `defaults.bump_on: all` gives every dependent a patch release.
  Without it a dependent on npm would keep pinning the old version.
- **Two projects are not released in one plan.** `@vipengele/react-charts` takes
  `@vipengele/react-tokens` as a published range from the registry. When both release together, toleo
  moves that range to the version being released, which is not on npm yet and which the charts'
  lockfile does not know, so `pnpm install --frozen-lockfile` fails. `react-ui` is released first and
  `react-charts` in a release of its own, and the release pull request's checks refuse the two
  together.
- **Every package that is not private is listed.** `toleo-validate.yml` compares `.toleo.yaml` with
  the manifests on each release pull request.
- **The build holds no credentials.** `toleo-build.yml` runs third-party scripts and hands over
  `dist/`. `toleo-ship.yml` installs with `--ignore-scripts`, takes the manifest from the checkout and
  publishes through npm trusted publishing, with provenance, in the environment `npm-release`.
- **A trusted publisher names `toleo.yml`.** npm checks the file of the workflow that starts the run,
  not the reusable workflow that publishes.
- **The first toleo release starts every package at 1.1.0**, above the 1.0.0 all of them hold on npm.
  `bootstrap_sha` starts its changelog at the 1.0.0 release.

## Considered options

- **Keep one version per project.** toleo has no groups of modules, so every release would have to
  force and set the version of each package by hand. What the shared version gave, a set of packages
  known to work together, the exact pins give already.
- **Keep the tag-triggered workflow.** A tag can be pushed on any commit, and the versions and notes
  were prepared by hand.

## Consequences

- Packages of one project drift apart in version. A consumer upgrades `@vipengele/react-ui` and gets
  the siblings it was released with.
- A peer dependency on a sibling is `workspace:^`, packed as a range, so a consumer who installs the
  peers directly picks compatible versions rather than equal ones.
- The documentation site has no project tag to build from. `pages-deploy.yml` builds a project at the
  newest release of any of its packages and shows the version of the package named after the project.
