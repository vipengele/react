# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see
[SECURITY.md](../SECURITY.md).

## What this is and where it runs

A set of React packages published to the public npm registry under `@vipengele`. They run in the
browser, and during server rendering, inside an application somebody else writes and operates.
Nothing in this repository is a service, and nothing listens on a network. The only thing deployed
from here is a static documentation site on GitHub Pages: a landing page and one Storybook per
project (`.github/workflows/pages-deploy.yml`).

## What we protect

1. What npm serves under the package names released here. It runs in every application that installs
   them, with that application's access.
2. The ability to publish: the identity `.github/workflows/release.yml` exchanges for a short-lived npm
   credential, and the provenance it signs.
3. The key of the GitHub App that merges dependency updates, held by the `gt-bot` environment
   (`.github/workflows/dependabot-auto-merge.yml`).
4. The users of an application that renders these components: their session and what they type.
5. The content of the documentation site.

## Who is trusted

- **Maintainers of this repository**, to merge, release and configure it.
- **The developer of an application that uses the packages**, and whoever operates it. They decide what
  reaches a component. Link addresses, styles, theme values and custom content are used exactly as given, so
  the application checks any of these that come from its own users. The library's promise is that plain text
  is never treated as HTML.
- **The owner's own tools**, `gt`, `lydite`, `toleo` and `agentic-toolkit`.

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it, and so are forks, issue text and anything fetched from the network.

## Untrusted input

| Input | Enters at | Before it is used |
|---|---|---|
| Install scripts and build code of third-party packages | `pnpm install` and `pnpm build` in CI, release and site builds | in a release they run in the `build` job, which holds no publishing credential; the `publish` job installs with `--ignore-scripts` and accepts only `dist/` in the artefact it is handed (`.github/workflows/release.yml`) |
| Files in the build artefact of a release | the `publish` job | unpacked outside the checkout and refused when anything lies outside a package's `dist/`; the manifests published come from the checkout |
| A release tag's name | the `tag` job | matched against `<project>@vX.Y.Z` before any part of it is used |
| Files a user picks or drops | `source/react-ui/packages/ui/src/FileInput` | filtered in the browser by type, size and count, then handed to the application's `upload` |

## Logs, errors and telemetry

- Opaque internal IDs may be logged. A request or user object may be logged only when redacted.
  Credentials, session and reset tokens, and contact details, email addresses included, never are.
- A method that takes an ID assumes it receives an opaque one, so that ID is safe to log. Passing an email
  address, a name or another contact detail as an ID is the caller's error.
- The packages send nothing anywhere. A request is made only by a function the application passes in,
  such as `upload` or `loadOptions` (ADR-0028).
- The packages store nothing in the browser. An application that remembers a colour mode saves it
  itself (ADR-0034).
- The only console output is a fixed development warning about toast regions
  (`source/react-ui/packages/ui/src/Toast/toaster.ts`). It carries no application data.
- `ScopeProvider` carries the attributes the application gives it, such as a user ID, to code running
  inside that scope. It does not log or send them
  (`source/react-ui/packages/telemetry/src/ScopeProvider.tsx`).
- `ErrorBoundary` shows a fixed message by default and passes the error to `onError`. `FileInput` shows
  the message of a failed upload to the user, as the application's `upload` rejected with it.

## Secrets and releases

- A stored secret is used only through a GitHub environment that is protected to `main`. The token GitHub
  issues to each job is not a stored secret.
- A release is the merge of a release pull request on `main`, made by `toleo`. No tag starts one. This
  repository does not meet that yet: a pushed tag starts `.github/workflows/release.yml`. The change is tracked
  in [#352](https://github.com/vipengele/react/issues/352).

## Mechanisms to reuse

- **Rendering text**: React's own escaping. No package source sets HTML from a string.
- **A link that leaves the application**: `Link` with `external`, which sets
  `rel="noopener noreferrer"` (ADR-0021).
- **Installing dependencies**: each project's `pnpm-workspace.yaml` holds the rules: a seven-day wait for
  a new version, no version with weaker provenance than an earlier one, no transitive dependency from
  outside the registry, and install scripts only for the packages it lists.
- **Publishing**: `.github/workflows/release.yml`, through npm trusted publishing with provenance. No npm
  token is stored in this repository.
- **Third-party actions and downloads** in a workflow are pinned.

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| New versions of `@vipengele/*` packages are installed without the seven-day wait | the wait gives others time to notice a hijacked release, and these come from this organisation's own repositories (ADR-0016) | they are published by trusted publishing, with provenance |
| CI runs the owner's own tools at moving versions, such as `gt` at `@v5` | their owner is this repository's owner | the owner stays the same, and every third-party action or download is pinned |
| Dependabot's minor and patch updates merge without a person reading them (`.github/workflows/dependabot-auto-merge.yml`) | the waiting period gives others time to notice a bad release, and the checks must pass | the waiting period and the passing checks stay, and a major update needs a person |
| Once added, a dependency is trusted in every job, its install scripts included, even where a job publishes or signs | adding a dependency means vetting it | it was vetted when it was added |

## Out of scope

- A link address, style or theme value that an application passes on from its own users unchecked.
- A trusted party acting in bad faith.

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change under
   review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability. Code that turns a string into HTML is one.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
