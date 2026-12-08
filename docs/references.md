# Reference observations

Inspected read-only on 2026-11-07 in this workspace. These are observations of
local checkouts, not claims about remote default branches or a running deployment.

- `../shopping-list` at `fd31ec9` (`feat/manual-ghcr-releases`):
  `AGENTS.md`, `README.md`, `go.mod`, `web/package.json`, `Dockerfile`,
  `compose.yaml`, `compose.external.yaml`, `compose.tools.yaml`, `Makefile`,
  `.github/workflows/checks.yml`, `.github/workflows/release.yml`,
  `docs/releases.md`, and `scripts/release{,.test}.mjs`.
- `../vision-bill` at `3be3cd8` (`feat/shared-ui-release`):
  `AGENTS.md` and `.github/workflows/release.yml` establish its existing auth,
  independent service structure, and matching manual GHCR release pattern.
  Untracked work was present. No files or Git state were changed there.
- `../ui`: `package.json`, `src/lib/index.ts`, and shopping-list's shell usage
  establish published `@tendstead/ui` / `AppShell` / theme integration.

Roadbook originally copied the release tooling from Shopping List. Its current
workflow template uses the shared [Tendstead GHCR Action](https://github.com/tendstead/build-tools),
which includes the publishing recovery changes from [Vision Bill PR #22](https://github.com/tendstead/vision-bill/pull/22).
Alexander Heinecke is the sole recorded author of the original scripts. The
maintainer authorized reuse of those scripts under Elastic License 2.0.

The root `LICENSE` is the unmodified Elastic License 2.0 text obtained from
`https://raw.githubusercontent.com/elastic/elasticsearch/main/licenses/ELASTIC-LICENSE-2.0.txt`.
Third-party dependencies retain their own licenses; audit and preserve required
notices when implementation selects dependencies.

No live vision-bill integration contract, remote repository state, registry image,
package version availability or deployment infrastructure was verified. Reinspect
actual interfaces and toolchain compatibility at implementation time.
