# Changelog

## 2026-12-12 — Current OpenAI model definitions

Adopt the central definitions from Essentials commit
`3909070df9ddf6c9f01596d46db0f943cba8444c`. GPT-6.3 Astra replaces Astra 6.2
in the existing Astra variants and quality-build profile. The latest-version
policy applies within each intended OpenAI family: Astra 6.3, Sol 6.2,
Terra 6.1, and Luna 6. Roles, reasoning efforts, speed settings, other providers,
and local model profiles remain unchanged.

## 2026-12-08 — Central Agent Core definitions

Sync 108 managed public definitions from Essentials commit
`50d58d361f2bd777ac205653aa019dc9a3755cb6`, including 28 role definitions,
the role registry, and updated configuration guidance.

## 2026-11-24 — Agent Core 3.0.1

Adopt the public Agent Core configuration from Essentials 3.0.1 at
`80e615709e9a2414ef4b7ad716e2e6c6d173d89b`. The sync delivers 79 managed files,
removes 480 retired managed paths, and updates the ownership lock.

## 2026-11-21 — Go 1.26.11 security baseline

Raise the existing CI, security, release-preparation, and developer Go baseline
from `1.26.9` to `1.26.11` to address the reachable standard-library findings
`GO-2026-6859` (`net/http`) and `GO-2026-6809` (`crypto/x509`) reported by the
Agent Core sync pull request's hosted `govulncheck` job. Keep the Go `1.25.0`
module compatibility directive, dependencies, scanner versions, workflow
triggers, permissions, and all validation gates unchanged. This toolchain
correction does not publish a release or activate a local provider or host.
Official release and advisory evidence is recorded in `docs/99_sources.md`.

Refresh the existing consumer Agent Core source/count fields to the delivered
public payload at `111caf0d31fbf3f277c22616d38a8d02dd46844a` (558 managed
files). The ownership lock remains authoritative; no runtime activation is
claimed by this documentation correction.

Replace the obsolete Agent Core lock metadata check with fail-closed validation
of the current `essentials-files-v1` public lock, every declared file hash and
Git executable mode, and safe public ownership paths. Preserve consumer-owned
files and the separate complete pinned-source adoption checks.

## 2026-10-16 — Central Sol 6.1 definitions (DIST94-20261016-R1)

Adopt managed definitions from `04-llm-essentials@eec27d472b8b26f7f59fab4094f3a979b6bdbec1`:
8 Luna 6 High base roles, 11 Sol 6.1 Medium and 9 Sol 6.1 High. Astra and
explicit older variants remain repository choices. This includes source PR #92's
rules: no blanket `approvals_reviewer = "user"` overrides; native defaults
and existing host/project overrides determine the effective reviewer.
No new blanket reviewer setting. Parent examples remain inactive; no host
activation or agent/model execution. Account/client availability is unverified.

Raise the existing CI, security, release-preparation and developer Go baseline
from `1.26.6` to `1.26.9` to address the seven standard-library findings in
hosted govulncheck. Preserve workflow triggers, permissions and scanner versions;
no release or host activation. Official release evidence is in `docs/99_sources.md`.

## 2026-09-17 — Variante 2 und Reviewkorrekturen

Feste Modell-/Effortbindungen der 28 Basisrollen und native Obergrenze 8 sind
für alle Empfänger ausdrücklich bestätigt. Consumer-Richtlinie und Dokumentation
sind angeglichen. URI-Schemata, Steuerzeichen und äußerer Leerraum sind als
Lernreferenzen abgewiesen. Der zentrale Lernselektor prüft POSIX- und Windows-Pfade auf
jedem Host; verwaltete Dateien und Eigentumsliste folgen gemeinsam der korrigierten
Quelle `04-llm-essentials` bei `927131f2c6d0e32072942073dc5d315a1e2c0e85`.
Weitere belegte Randfälle (SCP-/Unicode-Referenzen, ASCII-Ausgabe, übertiefe
JSON-Strukturen und bekannte Credentialmarker) sind zentral korrigiert. Das
aktuelle offizielle Schema bestätigt die nativen agents-Felder für Variante 2.
Keine neuen Clones oder Änderungen an Hooks, Secrets und Live-Diensten.
Consumer-CI und Reviewabschluss vor Merge prüfen; Rücknahme per geprüftem Revert.

## Unreleased

- Sync the public Agent Core from `04-llm-essentials` at
  `937e047057217a1dc9a7bf18304a3df35562f54b` with the reviewed 28-role
  model definitions. Update the consumer validation contract to check the
  complete pinned payload, ownership lock, executable modes, public safety,
  and an unchanged second dry-run.

- Update the centrally managed public agent definitions from
  `04-llm-essentials` at `f3e3af0bf7a1` (209 managed files).

- Use native Codex permissions without mandatory per-worktree inventories;
  retain explicit project restrictions and existing safeguards under consumer
  ownership, with stricter read-only command classification.

- Clarified native, user-wide extension availability while preserving project
  restrictions and human action approvals. Added a pinned-source English
  configuration excerpt and updated per-file ownership without changing
  installed runtimes, agent roles, or native configuration.
- Restored the centrally managed public Agent Core from the exercised
  `2.0.0-rc.3` fallback to the same immutable `2.0.0-rc.4` payload through an
  exact SHA- and target-inventory-bound Candidate sync. Application, provider,
  release, setting, and live behavior remain unchanged.
- Exercised the governed Agent Core recovery path by rolling the managed
  public profile from immutable `2.0.0-rc.4` back to the approved
  `2.0.0-rc.3` fallback. Application, provider, release, settings, and live
  behavior remain unchanged; restoring RC4 requires a separate gated sync PR.
- Removed dynamic `eval` from GitHub metadata automation and made both local
  GitHub helpers plus the dispatch workflow permanently contact-free and
  preview-only.
- Added fifteen dependency-free automation, public-safety, and release-artifact
  tests, including redacted secret findings, symlink/private-path rejection,
  binary-secret and symlink races, malicious archive traversal, checksum
  validation, and six SBOMs.
- Added Ubuntu race detection and a non-publishing GoReleaser/Syft contract job;
  the tag workflow now requires the same read-only preflight before release.
- Grouped Dependabot minor/patch updates for Go modules and GitHub Actions,
  bounded open PRs, and retained independent review for major upgrades.
- Consolidated the seven stale open Dependabot changes into this reviewed
  hardening line: checkout/setup-go v7, CodeQL v4.37.9, GoReleaser Action
  v7.2.3, go-toml v2.4.2, Prometheus client v1.24.1, and its Go 1.25 module
  floor. All hosted actions remain pinned to immutable commits.
- Pinned hosted runner labels and removed the unused release OIDC permission.
- Corrected the documented Agent Core baseline to the immutable public
  `2.0.0-rc.4` lock already present in the repository.
- Fixed CI scope detection for very large change lists by consuming the full
  input, preventing `grep -q` and `pipefail` from turning a positive match into
  `run_heavy=false` after SIGPIPE.
- Hardened GitHub Actions with full-SHA action pins, bounded runtimes,
  PR-only cancellation, fail-open documentation scope detection, and removal
  of the duplicate Ubuntu cross-OS test.
- Kept all required check names stable while allowing labeled Dependabot
  dependency PRs to bypass human milestone/changelog bookkeeping; label and
  milestone events now refresh those checks.
- Changed organization bootstrap to dry-run by default.
- Updated the CI, security, release, and local development Go baseline to
  `1.26.6`, incorporating all ten security fixes from the Go 1.26.6 release
  and remediating the reachable `GO-2026-5972`, `GO-2026-6089`, and
  `GO-2026-6090` findings reported by `govulncheck` under Go 1.26.5.
- Updated the CI, security, release, and local development Go baseline to
  `1.26.5`, closing the standard-library `GO-2026-5856` finding reported by
  the pilot pull request's `govulncheck` job.
- Migrated repository agent configuration to the centrally maintained Agent
  Core public profile, including a pinned lockfile, linked-worktree gate,
  adaptive subagent routing, guarded hooks, public-safe templates, and local
  `PROJECT_PROFILE.md`/`docs/REPO_POLICY.md` extensions. Removed the superseded
  copied orchestration pack and its model-pinned verifier.
- Documented the post-release closure state:
  - `main` is the only local branch after the first beta publication and the closure PR merge.
  - Unrelated Dependabot branches and pull requests were left untouched.
  - `v0.5.0-beta.1` remains the current usable beta baseline.
  - Environment-specific follow-up validation is deferred until after an external lab audit.
- Added first beta release implementation work:
  - `init` CLI command for starter config generation.
  - `doctor` CLI command for config, command, output, metrics, and read-only Codex collection diagnostics.
  - OS-specific default config and snapshot paths for Linux, macOS, and Windows.
  - Cross-OS unit-test workflow coverage for Ubuntu, macOS, and Windows.
  - GoReleaser targets for Linux, macOS, and Windows on `amd64` and `arm64`.
  - Syft release-toolchain checks for archive SBOM generation.
- Updated Codex App Server integration:
  - Uses current `clientInfo` initialization shape plus `initialized` notification.
  - Accepts App Server responses that omit the JSON-RPC version field.
  - Skips App Server notifications while waiting for matching responses.
  - Resolves non-path Codex commands through `PATH`.
  - Enforces an explicit Codex RPC allowlist before transport calls.
  - Supports current `account/rateLimits/read` bucket responses with `rateLimitsByLimitId`.
- Prepared the first beta release:
  - Updated CI, security, and release Go pins to `1.26.4` for current Go standard-library vulnerability fixes.
  - Installed Syft in the release workflow before GoReleaser runs archive SBOM generation.
  - Changed the default Codex App Server command argument to `app-server` for current Codex CLI releases.
  - Added top-level and command-level CLI help handling.
  - Set the development fallback version to `0.5.0-beta.1-dev`; release builds still inject the tag version.
- Added initial public implementation scaffold for `llm-usage-exporter`.
- Added:
  - `go.mod` and Go project layout.
  - Configuration loading with JSON/YAML/TOML + environment overrides.
  - Internal neutral data model and collector/exporter abstractions.
  - Codex collector with App Server JSON-RPC client and policy guards.
  - JSON and Prometheus exporters.
  - Basic CLI (`serve`, `snapshot`, `validate-config`, `version`).
  - CI, CodeQL, Dependabot, and release workflow scaffold.
- Added deployment readiness artifacts:
  - `docs/deployment.md`, sample config and systemd unit.
  - `.github/workflows/*` for CI, security checks, and release.
  - `.goreleaser.yaml` for release archive and SBOM generation.
- Hardened configuration handling:
  - Environment overrides now fail fast on invalid values.
  - Duration parsing supports `d` and `w` units for convenience.
- Added focused tests for service and configuration validation paths.
- Added `go vet` into CI.
- Changed linker-injected version variable from `const` to `var` to support release pipelines.
- Added repository organization hardening for public operations:
  - Milestone enforcement workflow for pull requests.
  - Issue templates for bug reports and feature requests.
  - Milestone-first roadmap and operations guidance.
- Added milestone release-note automation:
  - New workflow `.github/workflows/milestone-release-notes.yml` to export all milestone items and optionally create or update a draft release.
  - New maintainer runbook `docs/milestones.md`.
- Enhanced milestone notes workflow to accept milestone dispatch by title as an alternative to number.
- Added release runbook `docs/release.md` covering milestone freeze, notes generation,
  and release sequencing.
- Cross-linked release process from `docs/deployment.md`.
- Added changelog enforcement workflow `.github/workflows/changelog-check.yml` requiring `CHANGELOG.md` updates for PRs unless labeled `no-changelog-required`.
- Added `scripts/bootstrap-github-org.sh` to provision milestones (`0.1`–`0.4`) and control labels for the repository workflows.
- Added `.github/workflows/bootstrap-github-org.yml` to run the bootstrap script from GitHub Actions.
- Extended bootstrap automation to optionally apply branch protection for the target branch, including required check contexts aligned to existing workflows.
- Updated bootstrap helper to support `DRY_RUN=1` without GitHub authentication by deferring repository resolution until runtime.
- Hardened local development and repository automation:
  - Updated GitHub Actions to current major versions and Go `1.26.3`.
  - Added `scripts/dev-env-check.sh`, `scripts/check.sh`, and `scripts/bootstrap-github-settings.sh`.
  - Split GitHub metadata bootstrap from admin-level repository settings.
  - Made milestone enforcement fetch the current pull request state before failing.
  - Added additional repository labels for dependencies, automation, security, provider, core, docs, and release work.
  - Added repository CODEOWNERS.
- Hardened the MVP runtime:
  - Added provider-level timeout parsing and validation.
  - Fixed Codex JSON-RPC framed response parsing.
  - Added JSON-RPC response version validation and frame size limits.
  - Made Codex collector RPC dependencies mockable.
  - Treat more Codex rate-limit schema drift as hard errors.
  - Normalized provider error snapshots so degraded and unavailable output still follows the public schema.
  - Redacted sensitive-looking provider error text, including bearer headers and JSON-like secret fields, before snapshot export.
  - Preserved `last_successful_at` across later provider failures.
  - Made `snapshot` exit non-zero when all providers fail after printing the error snapshot.
- Expanded tests for Codex collector/client behavior, config validation, JSON export, Prometheus export, redaction, and scheduler failure state.
- Added a versioned JSON schema for `usage.snapshot.v1alpha1`.
- Added a deferred Claude Code provider policy documenting why it is not safe to collect by default yet.
- Updated the long-running task log with the live PR, branch-protection, and milestone completion audit status.
- Updated Go module dependencies for TOML parsing and Prometheus export to the current Dependabot targets.
- Clarified the 0.3 provider-policy milestone, added an explicit 0.4 operations milestone, and documented Codex `initialize` as JSON-RPC session setup.
- Moved generated manual environment remediation steps to the ignored `.codex/state` area by default.
- Logged closure of superseded Dependabot pull requests after their updates were consolidated into PR #8.
- Recorded explicit admin merge approval for PR #8 in the task log.
- Recorded the final merged-main verification checkpoint for the 0.1-0.4 implementation baseline.
- Adjusted branch-protection bootstrap defaults for single-maintainer operation by setting required approving reviews to `0` while keeping required status checks.

## 0.0.1

- Repository bootstrap and research/plan documentation.
