# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.19] - 2026-12-30

Automated dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.2.10 to 4.2.11 in the python-minor-patch group (#87)

## [0.4.18] - 2026-12-23

Automated dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.2.8 to 4.2.10 in the python-minor-patch group (#84)
- ci: bump github/codeql-action from 4.39.6 to 4.39.7 in the actions-minor-patch group (#85)

## [0.4.17] - 2026-12-16

Automated dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.2.6 to 4.2.8 in the python-minor-patch group (#81)
- ci: bump github/codeql-action from 4.39.5 to 4.39.6 in the actions-minor-patch group (#82)

## [0.4.16] - 2026-12-10

Dependency release; no code changes.

### Changed

- deps: bump fastmcp from 4.1.6 to 4.2.6 in the python-minor-patch group (#75, #77, #79)
- Gate dependency resolution at 3 days (#74)
- ci: bump github/codeql-action (#76, #78)

## [0.4.15] - 2026-11-18

Automated dependency release; no code changes.

### Changed

- deps: bump opentelemetry-api from 1.45.1 to 1.45.2 (#69)
- deps: bump dnspython from 2.9.1 to 2.9.2 (#70)
- ci: bump github/codeql-action from 4.39.1 to 4.39.3 in the actions-minor-patch group (#71)
- deps: bump fastmcp from 4.1.5 to 4.1.6 in the python-minor-patch group (#72)

## [0.4.14] - 2026-11-11

Automated dependency release; no code changes.

### Changed

- deps: bump the python-minor-patch group with 3 updates (#67)

## [0.4.13] - 2026-11-04

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.0 to 4.39.1 in the actions-minor-patch group (#64)
- deps: bump fastmcp from 4.1.2 to 4.1.4 in the python-minor-patch group (#65)

## [0.4.12] - 2026-11-02

Security release; no code changes.

### Security

- `authlib` 1.7.2 → 1.9.2: CVE-2026-96760 (CRITICAL, signature verification
  bypass), CVE-2026-114615, CVE-2026-114616, CVE-2026-116672 (HIGH).
- `dnspython` 2.8.0 → 2.9.1: CVE-2026-114605 (HIGH, denial of service).
- `joserfc` → 1.7.7: CVE-2026-119283 (HIGH, denial of service).

All three are transitive (`fastmcp`, `pydantic[email]`) and were flagged by
the Trivy `image-scan` on `main`.

### Changed

- deps: Bump fastmcp from 4.1.0 to 4.1.1 in the python-minor-patch group (#54)
- ci: Bump github/codeql-action from 4.38.3 to 4.39.0 in the actions-minor-patch group (#55)
- deps: Bump opentelemetry-api from 1.43.0 to 1.45.1 (#57)
- deps: Bump fastmcp-slim from 4.1.1 to 4.1.2 (#58)
- ci: weekly auto-release of bot-merged dependency updates (#59)
- deps: bump authlib, dnspython and joserfc for image-scan CVEs (#60)

## [0.4.11] - 2026-10-22

Security rebuild; no code, dependency or behavior changes.

### Security

- Rebuilt on the current `cgr.dev/chainguard/python` base, picking up
  `ca-certificates-bundle` 20260909-r3, which fixes CVE-2026-111943 (HIGH,
  man-in-the-middle via untrusted intermediate certificates). Flagged on the
  published v0.4.10 image by the scheduled Trivy scan on 2026-10-21.

## [0.4.10] - 2026-10-13

### Changed

- `fastmcp` 4.0.10 → 4.1.0 (#48), which adds `beartype` as a new transitive
  dependency. Lockfile only — the unit and BDD suites pass on it.
- Dev: `mako` 1.3.12 → 1.4.2 (#46), pulled in by `pytest-bdd`; not in the image.
- CI: `github/codeql-action` 4.38.2 → 4.38.3 (#47).
- **Fewer Dependabot PRs** (#49). Each ecosystem (`docker`, `github-actions`, `uv`)
  now groups its minor + patch bumps into a single weekly PR, and a 7-day
  `cooldown` skips releases until they have settled — so fast-moving deps like
  `fastmcp` and `github/codeql-action` arrive as one bump to the latest rather
  than a PR per release. Major bumps still come as individual PRs, and security
  updates are not delayed by the cooldown.

## [0.4.9] - 2026-10-12

### Security

- `pyjwt` 2.13.0 → 2.15.0 (#42), which includes security fixes (see the
  upstream 2.14.0 changelog). It is a transitive dependency of the FastMCP auth
  stack; the image installs from `uv.lock`, so the fix only reaches users in a
  published release.

### Changed

- `fastmcp` 3.4.7 → 4.0.10 (#35, #38, #40, #44), which brings `mcp` 1.28.1 →
  2.2.0 and swaps `httpx`/`httpcore` for `httpx2`/`httpcore2`. Lockfile only —
  the `pyproject.toml` constraints are unchanged, and the unit and BDD suites
  pass on the new stack. The published 0.4.8 images still run FastMCP 3.
- `anyio` 4.14.1 → 4.14.2 (#37).
- Dev: `pytest-bdd` 8.1.0 → 9.0.0 (#43).
- CI: `github/codeql-action` 4.37.7 → 4.38.2.

## [0.4.8] - 2026-08-24

### Fixed

- `make release` can now resume a release branch that exists **locally but was
  never pushed** — the state a run lands in when it dies between `git commit` and
  `git push` (a dropped network is enough). The resume check only looked for the
  branch on the remote, so this fell through to the fresh path, failed
  `git checkout -b` on a branch that already existed, and checked `CHANGELOG.md`
  against `main`, where the promoted section no longer lives. Cutting v0.4.7 hit
  exactly this and needed a manual `git push` to recover. The new branch pushes
  the existing commit and never re-runs the version bump, so a resume cannot
  double-bump.

### Changed

- Bumped `fastmcp` 3.4.6 → 3.4.7 and `github/codeql-action` 4.37.6 → 4.37.7.
  Both bumps had passed CI since 2026-08-17 but sat unmerged: a GitHub incident
  that day returned 429/503 while runners downloaded actions, which failed the
  `auto-merge` job on one PR and the required `scan` check on the other. Re-running
  the failed jobs cleared both.

## [0.4.7] - 2026-08-15

### Documentation

- Quick start now covers **Hermes Agent** alongside Claude Code: `hermes mcp add
  hello --command uvx --args mcp-hello-server` to register the server and
  `hermes mcp test hello` to check the connection. Hermes takes the command and
  its arguments as separate flags rather than after a `--` separator, and reads
  richer setups from its `config.yaml`; links to the
  [Hermes MCP guide](https://hermes-agent.nousresearch.com/docs/guides/use-mcp-with-hermes).

### Changed

- `make docs-pr` now attributes its commits to `Claude Opus 5` rather than the
  stale `Claude Opus 4.8`.

## [0.4.6] - 2026-08-15

### Changed

- **Pin the Trivy scanner to 0.74.0.** `make scan` ran an unpinned
  `aquasec/trivy` (locally cached at 0.72.0) while CI ran v0.70.0 — the default
  bundled by `aquasecurity/trivy-action@v0.36.0` — so a local scan and the
  required `scan` check used different scanners. Both now pin 0.74.0, via a
  `TRIVY_VERSION` variable in the Makefile and a `version:` input on each
  trivy-action step. No new findings: the image is still 0 CRITICAL/HIGH.

## [0.4.5] - 2026-08-06

### Documentation

- Document the tool annotations in the README: a `Title` column on the tools
  table, and an "Annotations" section covering what `readOnlyHint` /
  `openWorldHint` mean, why `destructiveHint` / `idempotentHint` are
  deliberately unset (the spec makes them meaningful only when `readOnlyHint`
  is `false`), and what a tool that writes state or reaches the network should
  set instead. Notes that annotations are hints a client may ignore, not a
  security boundary.

## [0.4.4] - 2026-08-06

### Added

- **Tool annotations.** `server_info` and `greet` now advertise
  `readOnlyHint: true` / `openWorldHint: false` plus human-readable titles
  ("Server Info", "Greet"), so MCP clients can present them properly and treat
  them as safe reads instead of assuming they might have side effects.

## [0.4.3] - 2026-08-05

### Changed

- **Releases now go through a PR.** `make release` opens a `release/vX.Y.Z` PR
  carrying the version bump and the CHANGELOG section, waits for main's required
  checks, merges it, and only then cuts the tag. It previously committed the bump
  straight to main, which succeeded only because branch protection let admins
  bypass it — so the release commit reached main without running `unit`/`bdd`,
  and the published tag was built from a commit no check had ever seen. The
  target is re-runnable: a stopped run resumes its existing release branch
  instead of bumping the version again.
- `make release` now accepts an uncommitted `CHANGELOG.md`, carrying that edit
  into the release PR so the notes and the version land in one commit.
- `make release` waits for the PR's check runs to register before watching them.
  `gh pr checks --watch` fails immediately with "no checks reported" if it is
  called in the gap between opening the PR and the workflows appearing, which
  aborted the first run of this flow.
- `make release`'s CHANGELOG check now looks on the release branch when resuming
  rather than always in main's working tree. Once a run has committed the
  promoted section onto `release/vX.Y.Z`, main no longer has it, so every resume
  failed the check that the first run had already satisfied.

### Fixed

- Branch protection on `main` no longer exempts administrators
  (`enforce_admins`), closing the bypass that let release commits skip the
  required checks.
- The Trivy image scan (`scan`) is now a **required** check alongside `unit` and
  `bdd`, so a fixable CRITICAL/HIGH can no longer merge to main — previously it
  only turned main red after the fact, which is how a HIGH-severity cryptography
  CVE sat on the default branch.

## [0.4.2] - 2026-08-05

### Security

- Bumped the transitive `cryptography` dependency from 49.0.0 to 50.0.0, which
  fixes **CVE-2026-69247** (HIGH): PKCS#7 decryption exposed distinguishable
  errors and timing when unwrapping a `RecipientInfo`'s `encryptedKey`, usable
  as a Bleichenbacher oracle. The published image had been failing the
  `image-scan` Trivy gate on this CVE until the bump landed.

### Fixed

- Dependabot never checked this project's Python dependencies. The config
  declared `package-ecosystem: pip`, which does not pick up `uv.lock`, so the
  weekly Python update opened **zero** PRs from the day it was added — every
  Dependabot PR to date had been `github-actions` or `docker`. The one Python
  bump that did land arrived as a *security* alert, which detects the package
  manager itself and ignores the config. Switched the entry to
  `package-ecosystem: uv`.
- `dependabot-auto-merge.yml` matched only the `docker` and `pip` ecosystems, so
  even once uv PRs began arriving they would never auto-merge. Added `uv` to the
  minor/patch auto-merge allowlist (`pip` kept as a fallback). Major bumps still
  stay manual.

### Changed

- `fastmcp` 3.4.4 → 3.4.5 — the first Python dependency PR the weekly schedule
  has ever produced, opened and auto-merged within minutes of the fix above.
- `github/codeql-action` pinned from `4` to `4.37.4`.

## [0.4.1] - 2026-07-15

### Fixed

- README version badges (PyPI, Python versions) could display a stale version or
  "not found" — their images were cached by GitHub's camo proxy at first render,
  before the package existed on PyPI. Appended `cacheSeconds` to the shields.io
  URLs to change the proxy cache key and force a fresh fetch.

### Added

- Note under the badge row explaining that the version badges are cached images
  (shields.io and PyPI's own image proxy) that may briefly lag a fresh release,
  pointing to the release/tag, the PyPI page heading, and the `server_info` tool
  for the authoritative version.

## [0.4.0] - 2026-07-15

### Added

- **Published to PyPI** as
  [`mcp-hello-server`](https://pypi.org/project/mcp-hello-server/) — run it with
  no Docker and no clone via `uvx mcp-hello-server`, or install it with
  `pipx install mcp-hello-server` / `pip install mcp-hello-server`.
- `publish-pypi` GitHub Actions workflow: tests on Python 3.11–3.13, then builds
  and uploads the sdist + wheel via **trusted publishing** (OIDC, no stored
  token). It fires on the same `v*` tag as the GHCR / Docker Hub publishes, so a
  single `make release` fans out to all three registries.
- `LICENSE` file (MIT) — now shipped inside both the sdist and the wheel.
- Trove `classifiers` and an `Issues` project URL in the package metadata.

### Changed

- README reworked to be **dual-runtime**: the PyPI/`uvx` path and the Docker path
  are presented as equal first-class options (badges, intro, and quick start),
  rather than leading with Docker — so PyPI visitors aren't steered into a
  container they don't need.
- The sdist now ships a lean source/tests/metadata allowlist (108 KB → 12 KB),
  excluding local tooling (`.claude/`, `CLAUDE.md`) and the Docker/CI files that
  the previous build leaked.

## [0.3.0] - 2026-07-13

### Changed

- `make release` now verifies that `CHANGELOG.md` has a `## [X.Y.Z]` section for
  the version being released **before** it bumps, tags, or pushes anything. The
  target version is computed with `uv version --dry-run` (no mutation), and the
  release aborts early with a helpful message if the entry is missing — so a
  release can no longer be cut with empty auto-generated GitHub Release notes.

## [0.2.0] - 2026-07-13

### Changed

- `make release` now creates the matching **GitHub Release** automatically
  (`gh release create`) after pushing the tag, using that version's
  `CHANGELOG.md` section as the release notes (extracted with `awk`).
  Previously the target only pushed the tag, so the Releases page drifted
  behind the tags and published images — `v0.1.2` had a tag and images but no
  Release object until it was created after the fact.

### Documentation

- Refreshed the Docker badges and image pull instructions in the README.

## [0.1.2] - 2026-07-13

### Changed

- Switched the Docker base image from `python:3.12-slim-bookworm` (Debian) to a
  distroless **Chainguard/Wolfi** Python base (`cgr.dev/chainguard/python`). The
  Debian base carried 4 CRITICAL + 17 HIGH OS-package CVEs with **no upstream
  fix available** (perl, zlib, sqlite, util-linux, ncurses); the Wolfi image
  ships those packages away entirely and scans **0 vulnerabilities at every
  severity**. The venv is built on the matching `-dev` image so its interpreter
  resolves at runtime; the runtime is smaller (231 MB vs 341 MB) and still runs
  as a non-root user. The previous `apt-get upgrade` and `useradd` steps are
  gone (no package manager / already non-root).
- `make scan` now fails on fixable CRITICAL/HIGH vulnerabilities
  (`--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`), matching the CI
  gate for local parity.

### Security

- Automated container image vulnerability scanning with Trivy. The new
  `image-scan` workflow builds the image and fails the build on **fixable**
  CRITICAL/HIGH vulnerabilities on every pull request and push to `main`, and
  the `publish` / `publish-dockerhub` workflows run the same gate **before**
  pushing so a vulnerable image can't reach GHCR or Docker Hub.
- Added a `scan-scheduled` workflow that re-scans the published `:latest` image
  daily and uploads results (all severities, including unfixed) to the GitHub
  Security tab, catching CVEs disclosed after build time.
- Added a Dependabot config (`.github/dependabot.yml`) opening weekly update PRs
  for the Docker base image, GitHub Actions, and Python dependencies, and
  enabled Dependabot alerts + security updates on the repository.

## [0.1.1] - 2026-07-10

### Documentation

- Add a "Quick start — demo an MCP server in 2 minutes" section to the top of
  the README: a client-driven walkthrough (add → verify → ask → remove) using
  the published Docker Hub image, aimed at someone seeing how an MCP client
  discovers and calls tools for the first time, plus an HTTP alternative.

## [0.1.0] - 2026-07-10

### Added

- Initial release: a minimal FastMCP server with two tools —
  - `server_info()` — a health/status check reporting the app name, version,
    uptime, supported greeting languages, and default language.
  - `greet(language?, name?)` — a friendly greeting in one of a handful of
    languages (english, spanish, french, german, italian, portuguese, japanese,
    hawaiian), defaulting to English. Accepts a language name, alternate
    spelling, or ISO code (case-insensitive), and an optional `name` to
    personalize the message.
- CI test/bdd workflows and GHCR + Docker Hub publish workflows.

[unreleased]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.19...HEAD
[0.4.19]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.18...v0.4.19
[0.4.18]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.17...v0.4.18
[0.4.17]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.16...v0.4.17
[0.4.16]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.15...v0.4.16
[0.4.15]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.14...v0.4.15
[0.4.14]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.13...v0.4.14
[0.4.13]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.12...v0.4.13
[0.4.12]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.11...v0.4.12
[0.4.11]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.10...v0.4.11
[0.4.10]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.9...v0.4.10
[0.4.9]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.8...v0.4.9
[0.4.8]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.7...v0.4.8
[0.4.7]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.6...v0.4.7
[0.4.6]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/mitchallen/mcp-hello-server/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/mitchallen/mcp-hello-server/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/mitchallen/mcp-hello-server/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/mitchallen/mcp-hello-server/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/mitchallen/mcp-hello-server/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/mitchallen/mcp-hello-server/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/mitchallen/mcp-hello-server/releases/tag/v0.1.0
