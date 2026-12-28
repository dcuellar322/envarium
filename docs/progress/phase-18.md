---
title: "Phase 18: Cross-platform hardening and open-source v1.0"
description: Implementation evidence for Envarium product phase 18.
category: contributor
audience: [contributor, maintainer]
lastVerified: 2026-10-20
---

## Implemented

- Replaced platform assumptions with native Linux and Windows adapters: portable
  listener inspection, Linux terminal/editor launch, owner-only Windows named
  pipes, Job Object process-tree ownership, ConPTY terminals, Windows Credential
  Manager reads, and reviewed URL launch validation.
- Promoted the product, project manifest, plugin protocol, plugin manifest,
  generated schema, desktop shell, and examples to stable `1.0.0`/v1 contracts.
  Legacy alpha manifests normalize in memory and have an explicit preview-first,
  backup-preserving file migration command.
- Added offline database inspection, explicit backup, and preview/write migration
  commands. Automatic upgrades now verify the source and a private consistent
  backup before applying migrations, refuse newer schemas, and preserve projects,
  accepted manifests, audit history, settings, and all other durable records.
- Added native adapter and sidecar CI matrices, a cross-platform sidecar builder,
  GoReleaser archives/checksums/CycloneDX SBOMs, platform desktop bundles,
  Apple/Windows/Linux signing hooks, Tauri updater signatures, Sigstore bundles,
  GitHub artifact attestations, CodeQL, dependency review, and secret scanning.
- Added fail-closed nightly/alpha/beta/stable tag classification, exact-tag
  checkout for manual releases, prerelease marking, and a scheduled unsigned
  cross-platform nightly CLI snapshot with short artifact retention.
- Published the v1 compatibility/deprecation policy, platform and WSL behavior,
  data migration and restore-based downgrade procedures, release matrix,
  contributor setup, adapter guide, manifest reference, privacy policy, support
  policy, troubleshooting guide, threat model, and runnable Compose/process
  examples.

## Architecture decisions

No accepted dependency direction changed. This phase completes the native
adapter and platform-order boundaries in ADR-0002 and ADR-0015, durable
migration rules in ADR-0005, runtime and terminal process ownership in ADR-0007,
the thin signed desktop shell in ADR-0009, local IPC and browser security in
ADR-0013, and optional authenticated federation in ADR-0016. The stable
identifiers are compatibility promises over those accepted boundaries rather
than a new architectural dependency.

## Exit criteria

- [x] Primary workflows have native macOS coverage and required Linux/Windows
  host matrices; the release checklist records the manual installer matrix.
- [x] Upgrade fixtures prove projects, accepted manifests, audit history, and
  preferences survive; every write migration creates and verifies a backup.
- [x] The v1 security review has no unresolved critical or high findings.
- [x] CLI, manifest, HTTP, MCP, plugin, and product compatibility and deprecation
  policies are public in the repository.
- [x] A new contributor can install, generate, test, build, and run the project
  from documented commands, working example manifests, and the enforced
  §19.2 fixture inventory.

## Verification evidence

The complete local quality gate passed on macOS: generated contracts, Go and
Rust formatting, vet, GolangCI, architecture checks, all Go and race tests,
schema migration tests, `govulncheck`, Vue lint/typecheck/unit coverage, browser
workflow and visual suites, production web/Go builds, Clippy, Rust tests, and
debug desktop packaging. Linux and Windows adapter suites compile from the
local checkout and are required as native hosted jobs before merge. The
GoReleaser v2 configuration and every GitHub workflow pass their configuration
linters. A local v1 daemon smoke test now reports API v1/schema 17; database
upgrade coverage preserves the revisioned settings singleton and value-free
audit history alongside the earlier project, manifest, and operation records.
The smoke discovered and approved the repository deterministically, listed the
project, inspected the database, and shut down cleanly.

Release-channel unit tests reject unknown or injection-shaped tags and classify
nightly, alpha, beta, and stable forms deterministically. The manual release
path resolves an existing tag before any build job begins; scheduled nightly
artifacts never receive stable signing or updater authority.

Signed/notarized release artifacts are deliberately created only by a reviewed
`v*` tag in the protected release environment. The workflow refuses partial
publication and leaves a draft release for human inspection; no signing key or
production release was fabricated during local verification.

## 2026-07-17 cross-platform regression evidence

- The forced-stop integration helper now ignores both POSIX `SIGTERM` and
  Windows `os.Interrupt`, matching the CTRL_BREAK path used by the Windows
  supervisor and preserving the expected `stopped_forced` result.
- Native macOS adapter tests pass, and the Linux and Windows adapter packages
  cross-compile from this checkout. The corrected Windows behavior remains
  required on the hosted Windows runner.

## 2026-07-20 V1 hardening evidence

The V1 security pass closed the findings identified in local browser, process,
filesystem, transport, certificate, persistence, and static-analysis review:

- Browser sessions now have idle and absolute expiry, browser mutations require
  same-origin requests and constant-time CSRF validation, dynamic API responses
  are non-cacheable, correlation identifiers are bounded and validated, and
  non-loopback browser listeners fail closed.
- Plugin and agent executables are resolved through symlinks, confined to their
  approved roots, checked for regular executable files, fingerprinted again
  immediately before launch, and supervised as whole process trees on Unix and
  Windows. Terminal Compose file paths use the same confinement rules.
- Private keys are accepted only from regular owner-private files. Telemetry
  does not follow redirects, fleet TLS validation handles the complete peer
  chain, support bundles publish without overwriting existing files, and agent
  installer outputs cannot escape through symlinks.
- Unsigned-to-signed conversions and persisted counters are range checked or
  saturated. Log deletion uses a rooted filesystem handle, workspace SQL uses
  explicit statements, and GolangCI/gosec reports zero findings under the
  repository's documented boundary-specific exclusions.

The production-readiness and maintainability pass also addressed behavior found
under real UI load:

- Runtime observations use a one-second, per-project singleflight snapshot with
  clone isolation and lifecycle invalidation. Port registry observations use a
  ten-second coalesced snapshot while safety-sensitive port suggestions always
  refresh. The global sidebar no longer triggers expensive host-wide listener
  scans, and project port data loads only on the Ports tab.
- Workspace project states are translated exhaustively into the operation
  kernel's durable step states. This fixes a constraint failure discovered by
  the browser start/stop flow and is covered by regression tests.
- Nine oversized Vue views and panels were split into domain-specific
  composables/components, dead UI code and duplicate mockups were removed, and
  architecture checks now enforce the 250-line non-style Vue target. Prettier is
  pinned and enforced alongside ESLint and the generated API type boundary.
- Playwright uses one worker, strict ports, and isolated non-reused servers, so
  a developer's unrelated local application cannot silently satisfy a test
  server probe.

Fresh verification from this checkout passed:

- `make lint`, `make test`, and `make test-race`; the frontend suite contains 49
  tests across 23 files and meets all configured coverage thresholds.
- `make test-e2e` with five browser workflows, including terminal persistence,
  a native process lifecycle, workspace lifecycle, and a real Docker Compose
  build/start/observe/stop/teardown flow.
- `make test-visual` with 14 Chromium visual and responsive-state checks.
- `make generate-check`, `make migrate-check`, `make platform-check`,
  `make test-plugin-sdk`, production web and Go builds, and the MCP Inspector
  tools/resources/prompts smoke test.
- `govulncheck` found no reachable or imported Go vulnerabilities; the one
  advisory in a required module is not called. `pnpm audit --audit-level high`
  found no known JavaScript vulnerabilities. A local RustSec scan of all 533
  locked desktop crates found no vulnerability advisories. It reported 17
  informational maintenance/unsoundness warnings in Tauri transitive crates;
  the affected `glib::VariantStrIter` API is not used by Envarium and the
  patched `glib` series is not compatible with the latest Tauri Linux GTK3
  graph. The security workflow scans the nested desktop lockfile so upstream
  fixes cannot pass unnoticed.
- Rust formatting, strict Clippy, all 11 Rust tests, and native macOS debug app
  and DMG packaging passed. The documentation site passed generation, type and
  content checks, lint, 19 tests, production build, and validation of 141 pages.

This local evidence does not substitute for the required hosted native Linux
and Windows jobs or release-environment signing, notarization, updater signing,
attestation, and artifact publication. The local desktop bundles are unsigned
debug artifacts; reviewed release credentials remain confined to the protected
release environment.

## 2026-07-20 pull-request CI follow-up

The first hosted V1 pull-request run exposed Windows-only assumptions that
cross-compilation cannot execute: plugin protection checked Unix mode bits,
support fixtures inferred ACLs from portable file modes, golden files inherited
CRLF checkout conversion, JSON fixtures embedded unescaped Windows paths, and
SQLite file URLs did not normalize drive-letter paths. The plugin process test
also stripped the `.exe` suffix from its copied helper. These boundaries now
use platform-specific executable policy, platform-neutral fixtures, preserved
executable suffixes, forced-LF goldens, and one Windows-safe SQLite DSN
constructor. The Go and frontend formatting checks are also split between jobs
with their required toolchains.

Focused package tests, both formatting gates, `make platform-check`, and the
full `make lint` gate pass locally. Hosted Windows execution and the remaining
pull-request workflows remain the merge gate.

## 2026-10-17 generated-site CI follow-up

The previous public-site CI failure was caused by a documentation change whose
generated `llms-full.txt` update was missing. Add `make site-generate-check` to
the unified local quality gate and use the same target in public-site CI. The
target regenerates CLI/API/schema documentation and both LLM indexes, then
requires a clean diff; it preserves the existing hosted consistency check.
Contributor guidance now requires these outputs in the same commit as their
source changes. The native adapter CI matrix also executes the new socket
package directly on macOS, Linux and Windows.

The local full-site browser run also exposed Astro's agent-environment behavior:
the preview CLI detaches, so Playwright sees its managed process exit while the
server remains orphaned. The test launcher now uses the pinned Astro preview
API in the foreground with explicit graceful shutdown; it serves the real
production build and preserves every existing browser, accessibility and
visual assertion. Required verification includes the unified local quality
gate and the full hosted matrix for the final master commit.

The first master commit, `d2f469a`, passes the full local `make quality`, all
hosted core CI jobs, public-site CI and public-site deployment. The full local
site suite passes 38 browser/accessibility cases with 14 intentional skips and
four visual cases. The new foreground preview server terminates with its test
run; no listener remains on its test port.

The hosted Rust audit then exposed RUSTSEC-2026-0367, RUSTSEC-2026-0368 and
RUSTSEC-2026-0369 in the Windows updater's ZIP 4 dependency. The published
updater still requires ZIP 4. Pin the
[upstream ZIP 9 fix](https://github.com/tauri-apps/plugins-workspace/commit/ba98bfadc4c868c9a7e1a226c83af528e1f11b89)
at its exact revision, with its required stable Tauri 2.12.4 runtime and 2.7.3
build tooling. The lockfile resolves ZIP 9.0.5. This is a temporary immutable
upstream pin until a patched updater release is published. Update verification
and archive support remain enabled; no advisory ignore is added.

The resulting local Rust audit reports zero vulnerabilities, with four upstream
maintenance warnings and one existing GLib unsoundness warning. Strict Clippy
and all seventeen native tests pass. The Windows sidecar job now also runs
`cargo check --all-targets --locked` against the native manifest so the
Windows-only archive dependency is compiled in hosted CI. Native app packaging
and the release-only updater path are additionally checked locally; compile-only
updater fixture values are not signed or installed release configuration.

The first hosted Windows-native check catches a previously uncompiled startup
path: an unconditional call to the macOS-only autostart builder method. Use the
plugin's cross-platform initializer instead, retaining explicit LaunchAgent
selection on macOS and the platform implementation elsewhere. The Windows
native compile gate remains enabled as regression coverage.

## October 2026 repair follow-up

The historical evidence above is retained. Current repairs and external
acceptance gates are recorded in the [repair evidence](security-cleanup-2026-10-18.md)
and [acceptance ledger](acceptance-status.md). Prelaunch manifest migration was
retired under ADR-0025; ordered database migrations remain supported.

## 2026-10-20 first-release platform scope

This slice implements [ADR-0030](../adr/0030-first-release-platform-scope.md).
Release qualification now covers macOS and Linux; Windows/WSL2 and WinGet
remain coming soon. It addresses the platform and distribution portion of
Phase 18's exit criteria without claiming signed installer acceptance.

- The protected release workflow builds macOS arm64/Intel and Linux x86_64
  desktop bundles only. GoReleaser and nightly snapshots emit four macOS/Linux
  CLI archives. Windows adapter/sidecar CI remains visible but nonblocking.
  Local quality gates require Linux cross-compilation; Windows cross-compilation
  is available separately through `make platform-check-windows`.
- Stable artifact validation requires both Mac DMGs, Linux AppImage/deb/rpm,
  and all four CLI archives with checksums. The authenticated updater requires
  the two Mac architectures and Linux x86_64, ignoring Windows assets.
- Package draft generation produces a reviewed Homebrew cask without invoking
  WinGet generation. Distribution monitoring leaves WinGet unavailable.
- Updated the roadmap, release checklist, platform/installation docs, ADR index,
  public-site/rebrand checklists, README, and acceptance ledger to match.
- Regression coverage uses a complete macOS/Linux-only release fixture, checks
  every missing supported artifact/updater target/signature, and verifies
  Windows assets do not enter the feed or package drafts. The real CLI archive
  smoke check requires exactly four platform/architecture archives.

Verification:

- Contract generation is clean (`make generate-check`); repository and
  architecture checks, Go formatting/vet/GolangCI, Vue lint/typecheck, all Go
  tests, plugin SDK checks, empty-database migrations, and the revised Linux
  cross-compilation gate pass. `govulncheck` reports no reachable/imported
  vulnerabilities (three advisories remain in unused required modules).
- `go test -race -p 2 ./...` passes. The initial unrestricted race run hit a
  plugin helper's 15-second startup deadline; the reduced-parallelism full run
  passed without implementation or test changes.
- All 93 frontend tests across 37 files pass with coverage on the pinned Node
  26.7.0 runtime and two workers. An initial run on the system's older Node
  timed out in the unchanged Docker-unavailable UI test under concurrent load;
  that test also passes in isolation.
- All six application browser workflows and 17 visual checks pass, including
  real Docker Compose and native worktree lifecycle flows.
- Site checks, lint, all 40 unit tests with coverage, production build, and
  content validation pass (122 HTML pages). Workflow actionlint, GoReleaser
  configuration validation, and all five release/signing-script tests pass.
- An unpublished GoReleaser snapshot builds exactly four macOS/Linux CLI
  archives; release staging, aggregate checksums, normalization, and the stable
  desktop completeness smoke check pass against those actual archives.
  Distribution monitoring leaves WinGet unavailable.
- Documentation generation is identical on repeat across all eight generated
  references/indexes. The standard `site-generate-check` compares to HEAD and
  therefore reports the intentional uncommitted documentation changes; the
  remaining quality checks run with that target omitted. A clean-checkout
  `make quality` remains required after committing the generated updates.
- Desktop formatting, strict Clippy, all 21 Rust tests, the native macOS sidecar,
  and macOS debug `.app`/DMG packaging pass. Production web/Go builds and the
  MCP Inspector tools/resources/prompts smoke test pass.
- The full site browser run records 219 passes, 84 intentional skips, and one
  WebKit keyboard-scroll assertion failure on the unchanged download
  verification page. That exact case passes in isolation (2.5 seconds) without
  source/test changes. All seven site visual comparisons pass without baseline
  updates. The full mobile accessibility crawl and public-page link/layout
  crawl pass.

Signed builds, hosted CI for the changed commit, and macOS/Linux clean-machine
install/update/migration/reinstall/uninstall remain release acceptance gates.
Windows/WSL2 launch and signing are deferred; no release is published by this
repository change.

## 2026-10-20 signed release candidate preparation

The first candidate uses the existing beta channel as `v1.0.0-beta.rc.1`.
The release workflow now propagates its validated tag version to the native
app configuration, bundled sidecar, Rust compatibility check, and updater
archive names. This prevents a candidate from identifying itself as stable
`1.0.0` and preserves the subsequent upgrade to the stable release. Regression
coverage checks the prerelease archive name and rejects a different bundled
prerelease version. Signing/notarization evidence will come from the protected
release workflow on the exact CI-qualified tag.

Focused preparation checks pass: release-channel Go tests verify the exact
`GITHUB_OUTPUT` version, workflow actionlint passes, all 22 Rust tests pass
with `ENVARIUM_VERSION=1.0.0-beta.rc.1`, and site tests (40), type/content checks,
lint, and documentation regeneration pass. The first candidate will remain a
draft prerelease for installer qualification; it is not a stable publication.

Linux desktop release packaging is pinned to Ubuntu 22.04, matching the
documented baseline and avoiding an accidental glibc requirement increase from
GitHub's `ubuntu-latest` migration to Ubuntu 26. Source CI remains current.

The first tagged build (`v1.0.0-beta.rc.1`, workflow 39439880867) exposed a
release-only configuration path bug: `pnpm -C ../..` runs the CLI from the
repository root, so `tauri.release.conf.json` was not found relative to the
desktop working directory. Apple key staging and Linux GPG key import passed;
the native build stopped before signing. The protected workflow now uses the
absolute workspace configuration path and the local release script uses its
repository-relative path. The failed tag remains immutable; the repaired
commit will qualify again in CI before `v1.0.0-beta.rc.2` is built.

An unsigned local smoke build through the exact `pnpm -C ../.. exec tauri`
directory switch passes with the repaired path, and both the generated app
bundle and bundled Go binary report `1.0.0-beta.rc.2`. Workflow actionlint and
documentation regeneration pass. The RC1 CLI archives/checksums/SBOM job passed;
the workflow correctly withheld a draft because native bundles failed.

## 2026-10-20 RC2 installer qualification

The immutable `v1.0.0-beta.rc.2` tag at `a8a87a6` passed exact-commit hosted CI
and the protected signing/notarization workflow. Artifact-level installer,
browser workflow, Linux package, migration, and retained-data checks are
recorded in the [RC2 qualification report](rc2-installer-qualification-2026-10-20.md).

Publication remains on hold: `data migrate --write` incorrectly reports an
unsupported newer schema as current even though daemon startup safely refuses
it, and documented plugin refresh/trust commands fail idempotency validation.
Real project-scoped MCP start/stop, observe-profile denial, and persisted agent
audit events pass against the packaged Intel binary. Clean-machine native
desktop integration and signed updater acceptance
also remain open. Source-build and container evidence must not be read as
completion of those human release gates; Windows/WSL2 remains deferred.

## 2026-10-20 CLI repairs for RC3

This slice addresses the two RC2 qualification failures under Phase 18's
primary-workflow and preserved-data exit criteria. No accepted architecture
decision changes; the plugin OpenAPI headers now describe the existing server
requirement rather than adding a new authorization rule.

- Migration preview and write commands reject a stored schema newer than the
  binary supports with `DATABASE_SCHEMA_NEWER` and conflict exit status 4.
  Read-only `data inspect` continues to report both versions for diagnosis.
- Plugin refresh, trust, enable, disable, health, and inspection now carry an
  explicit caller-generated idempotency key through the typed HTTP client.
  The OpenAPI source and regenerated Go/TypeScript bindings require that header.
  Browser mutation-header helpers retain their inferred required-key type.
- Regression coverage exercises all human/JSON and preview/write combinations
  against newer data, checks the stable failure and unchanged database bytes,
  and forbids backup/daemon side effects. A real CLI/IPC/daemon test runs the
  sample plugin's refresh/trust/grants/health/inspection/operation/revocation
  flow and checks trust confirmation and changed-fingerprint refusal.

The RC2 report remains historical evidence. RC3 must pass exact-commit CI and
the protected signed build before artifact-level qualification. Clean-machine
native desktop and signed updater gates remain explicit and are not closed
by these code repairs.

Local preparation verification passes the full Go suite, focused CLI/API
regressions, Go vet/GolangCI (zero issues), architecture/repository checks,
frontend formatting/lint/typechecking, and all 93 frontend tests. Go and
TypeScript clients and documentation were regenerated; content validation
passes. `govulncheck` reports no reachable/imported vulnerabilities. An initial
race run under concurrent local checks hit the existing cancellation test's
five-second database-setup deadline; its retry and the hosted race gate remain
part of qualification rather than being represented as a clean initial run.

The full local serialized race retry and hosted unrestricted race run passed.
Commit `7ffbbd5` passes all required hosted workflows. Actual RC3 CLI binaries
pass the repaired migration/plugin paths and MCP permission/audit checks on
Intel macOS, Linux x86_64 and emulated Linux arm64. Signed Linux packages pass
Ubuntu 22.04, Debian 12 and Fedora 44 installation/removal/reinstall with
nonempty data retained. The signed Intel app passes six browser workflows,
staged reinstall, and an actual RC2-to-RC3 upgrade preserving exact durable
project/manifest/audit/settings rows.

RC3's arm64 job failed twice after Apple accepted notarization: subsequent
validation found no stapled app ticket, so no draft was created. The pinned
[Tauri signing implementation](https://github.com/tauri-apps/tauri/blob/tauri-cli-v2.11.4/crates/tauri-macos-sign/src/lib.rs)
does not inspect the stapler process exit status. A narrow release-only
`xcrun` wrapper retries attachment and validates the app ticket before returning
to the bundler. This acts before disk-image/updater-archive creation, with
the independent post-build verification gates unchanged. Tests cover SDK
delegation, attachment/validation failures, bounded retries, and cancellation.

The product tag remains at `7ffbbd5`. A manual rebuild can use the corrected,
CI-qualified packaging workflow while still checking out that immutable tag;
quality checks require success for both source and workflow revisions, and
the release metadata/attestation distinguish them. Complete rebuilt-artifact
qualification and clean-machine human gates remain required.

## 2026-10-21 native GUI and isolated updater qualification

The signed RC3 artifact set passes independent integrity and provenance checks.
Native Linux GUI smoke checks pass for Ubuntu 22.04 and Debian 12 deb/AppImage
and Fedora 44 rpm under Xvfb software compositing: rendered production WebKit
UI, keyboard palette, settings navigation, hide-on-close, single-instance
reopening, and bundled daemon identity/schema. Fedora's extracted AppImage
fails EGL initialization in the headless environment, including diagnostic
software-rendering overrides; its normal desktop/FUSE launch remains open.

The exact pinned Tauri updater passes 32 isolated HTTPS checks on each of macOS
Intel and Linux, including genuine payload acceptance, altered/truncated bytes,
altered/missing/foreign signatures, cached tampering, TLS/HTTP enforcement,
same/older versions, and missing targets. A staged Mac app and Linux AppImage
upgrade from RC2 to RC3; populated data remains unchanged during installation
and preserves exact durable rows after daemon/native Linux GUI relaunch.
The fixture host uses Tauri's mock runtime with an explicit disposable install
path and a temporary test CA; production endpoint/key/configuration is unchanged.

Native-format qualification exposed a release blocker in the proposed feed:
deb/rpm binaries identify their package format, select the generic AppImage,
then refuse it as an invalid updater format. ADR-0031 adds required signed
deb/rpm catalog entries alongside the existing AppImage and two Mac entries.
The regression tests require all five payloads/signatures. Actual native
updater probes with matching bundle markers now select the right signed
package and reject altered cached bytes for every Linux installer format.
This repairs catalog generation without changing the signed RC3 binaries.

See [the RC3 qualification report](rc3-installer-qualification-2026-10-21.md).
Clean-machine, real GPU/Wayland/X11/FUSE, native integration, interactive package
authorization, and the complete production-pinned update/restart UI flow remain
manual gates. The owner reports that RC3 works on Apple Silicon; detailed OS and
integration coverage were not supplied. RC3 stays a draft; Windows stays deferred.


## 2026-10-21 security gate refresh

The new full CI run found certificate-trust advisories published after RC3 was
built: GO-2026-6809, RUSTSEC-2026-0382 and RUSTSEC-2026-0383. The pinned Go
patch moves to 1.27.3, rustls-webpki to 0.103.16 and webpki-root-certs to 1.0.10.
Vite moves to 8.2.4 across the workspace for GHSA-587h-7wmj-h5pm; the dependency
age exception is limited to that exact security patch. No audit gate or advisory
is disabled. Native binaries must be rebuilt as a new immutable candidate;
RC3 must remain a draft even if its earlier qualification checks pass.

Local patch verification passes the full Go suite and reachable-vulnerability
scan, 22 Rust tests and strict Clippy, 93 frontend tests, 41 site tests, frontend
and site type/lint checks, and both production builds. JavaScript audit reports
no known vulnerabilities; Rust audit has zero vulnerabilities and the same five
previously documented GTK warnings. Hosted CI and a newly signed candidate are
required before replacing the blocked RC3 in release planning.


## 2026-10-21 signed-version replay qualification

RC4 builds successfully from 3fba51b with all required source workflows green,
updated certificate trust, 31 attested assets and five verified updater payloads.
Native package/data/CLI and selected GUI checks pass; an actual signed Linux app
rejects altered bytes, updates itself and invokes its automatic GUI restart in
a container-only HTTPS/DNS fixture. The compatible old daemon remains alive;
existing candidate users need a separately reviewed daemon restart to load Go
security fixes. No real owner daemon or project is stopped.

The added replay test exposes a second release blocker: an old genuine signed
RC3 payload is accepted under an RC4 feed version. ADR-0032 enables the pinned
updater's signed-version policy, upgrades the official signer, and requires a
matching authenticated version during collection, final release validation and
catalog generation. Legacy/missing/duplicate/mismatched signed versions fail
closed. The old immutable candidates remain drafts; a newly signed candidate
must prove the repair against real historical payloads. See the
[RC4 qualification report](rc4-installer-qualification-2026-10-21.md).


The signed-version repair passes 44 site tests, including the real official CLI
with an ephemeral key, and 22 Rust tests plus strict Clippy. Type/lint checks,
production site build/content validation and JavaScript dependency audit pass.
RC4's original 32-case matrices pass on each native host; its separate replay
regression remains a deliberate failure. The actual Linux app update and its
final fixture teardown pass, with container DNS/trust restored and private test
TLS keys removed. Full hosted CI and a new signed candidate remain required.


The new official CLI changes generated native icon outputs. CI's brand drift
gate caught five stale files; they are regenerated from the unchanged canonical
brand source. Other platform raster bytes remain as reviewed where their
rounding already passes the established tolerance. Debian's actual AppImage
extraction-and-run runtime also passes the complete GUI smoke checks in a fresh
XDG runtime directory; direct extracted-AppRun portal behavior remains distinct.


The embedded archive CI smoke run uses unsigned CLI-only GoReleaser snapshots,
whose version intentionally differs from the nearest tag. Exact tag/version
matching applies whenever a native updater payload is present; CLI-only snapshots
still require a nonempty metadata version. An integration regression exercises
the actual preparation script and proves mismatched native metadata or missing
signatures fail without rewriting checksums. All 45 site tests, type and lint
checks pass locally. Native signature/version requirements remain mandatory.


## 2026-10-21 RC5 packaging correction

All required source workflows pass for immutable product tag RC5 at ec89875.
The first signed build validates Apple Silicon and CLI archives, but the newer
RPM library rejects the prerelease hyphen in the RPM Version. ADR-0033 records
a release-only Linux adapter: build the full SemVer once, package RPM using core
Version and Release 0.prerelease, verify unchanged product build output and
sidecar bytes, then sign the RPM for the full product version. Stable Release 1
sorts after candidates. Native marker and actual package/version checks remain
part of qualification. No immutable product tag or uploaded asset is replaced.

The Intel app also encounters Apple CloudKit network loss (stapler exit 68)
in its independent post-build validation. That validation now uses the reviewed
wrapper with bounded retries only for exit 68; missing tickets, cancellation,
code signatures and Gatekeeper checks remain fail closed. Regression tests cover
RPM metadata/command ordering, unexpected product changes, command failure and
cancellation, plus independent ticket-validation retries. Fedora's RPM itself
confirms RC4 < RC5 < RC10 < stable ordering for the normalized package fields.

## 2026-10-21 RC5 signed artifact qualification

The protected rebuild 39570180023 passes all jobs for product ec89875 and
packaging eb49bc2, using immutable `v1.0.0-beta.rc.5-packaging.1` without moving
the RC5 product tag. Its private draft contains 31 assets. Independent checks
verify 29 aggregate hashes, five version-bound updater signatures and every
uploaded digest against the exact packaging-workflow attestation. Both Mac
DMGs/apps pass signing/ticket inspection and Intel Gatekeeper; four CLI archives
and all desktop Go sidecars contain Go 1.27.3.

Actual Intel Mac, Linux x86_64 and emulated Linux arm64 CLIs pass data/plugin/MCP
qualification. Ubuntu/Debian deb and Fedora RPM pass install/remove/reinstall,
retained-data and prior-preview data checks. All six native Linux GUI cases
pass, including actual AppImage extraction-and-run on all three distributions.
The normalized RPM header and real native RPM marker verify.

Both native 35-case updater matrices pass, including genuine signed RC3 replay
rejection, tamper/key/TLS controls and valid installation. All three native Linux
formats select/download their matching payload and reject cached tampering.
The real signed Linux app rejects modified bytes, installs RC5 and automatically
restarts its GUI with exact retained rows, then rejects old/unversioned and
relabeled signed payloads. Fixture DNS/trust/keys are cleaned up. A staged Mac
RC2-to-RC5 native update passes codesign, daemon relaunch and exact populated rows.

The compatible old daemon intentionally survives GUI restart. Installation docs
now explain a safe owned-daemon restart and running-version verification to
activate the patched Go sidecar. Native Mac clean/quarantined GUI acceptance,
normal GPU/Wayland/FUSE sessions, desktop integrations, interactive package
authorization and full uninstall/restore acceptance remain human gates.
RC3/RC4 remain held; RC5 remains a draft. Windows stays coming soon. See the
[RC5 qualification report](rc5-installer-qualification-2026-10-21.md) for scope,
receipts, known advisory and the remaining checklist.

## 2026-10-28 security jobs and issue reconciliation

This maintenance slice maps to Phase 18's security review and supported-platform
workflow criteria. It preserves ADR-0009's thin Tauri shell, ADR-0025's browser
proof and rooted discovery boundaries, and ADR-0030's release scope. No accepted
architecture decision changes, migration or public API/schema change is required.

### Inventory and repairs

The review started from `07bc266ab4aacd84beee79459c6492c8a506786d` and inspected
every Security workflow job, main CI's vulnerability gate, all open CodeQL,
Dependabot and secret-scanning alerts, and all 23 open GitHub issues. The
[Security run](https://github.com/dcuellar322/envarium/actions/runs/40373084343)
passed CodeQL analysis, secret scanning and Rust auditing, but failed JavaScript
auditing; dependency review was correctly skipped on a push. A refreshed npm
audit found 25 advisory entries, including advisories published after that run.
GitHub secret scanning reported no open alerts.

| Dependency | Reviewed repair |
|---|---|
| Zod | Override affected versions to 4.6.6 for constrained-collection exhaustion |
| Undici | Keep separate major lines, patched to 7.30.1 and 8.12.2 for HTTP/TLS, redirect, integrity and buffering advisories |
| fast-uri | 3.1.9 for URI normalization and host/scheme confusion advisories |
| Astro | 7.3.3 for rendering and view-transition advisories |
| Vitest and coverage | Aligned 4.1.12 releases for mock registration and Windows traversal advisories |
| chi | 5.4.0 for GHSA-j6qf-3m9c-vwj3; Envarium does not call the affected forwarded-IP helpers |
| golang.org/x/crypto | 0.56.0 for GO-2026-6354 and GO-2026-6355; SSH is not imported by Envarium |
| Tokio | 1.53.3 for RUSTSEC-2026-0386 / issue #54 |

The strict ten-day dependency age gate remains enabled. Exact security-version
exceptions cover the patched fast-uri, Undici and Zod versions only. Both npm
auditing and dependency review now reject low-or-higher vulnerabilities.

Seven CodeQL allocation-size reports (#2, #3, #9–#13) identified unchecked sums
used only as capacity hints. Initial capacities now use one existing collection
length; ordinary append/map growth preserves every entry, argument, overlay and
failure without computing the flagged sums. No new collection limit is imposed.

Five unchanged CodeQL reports were reviewed independently and dismissed with
source-backed reasons in GitHub:

- #1: PTY creation is the authenticated typed terminal capability. The resolver
  requires trusted project metadata; the adapter preserves argument arrays.
  Only explicitly reviewed shell actions request interpretation. A new real-PTY
  regression proves semicolons and command substitutions remain literal.
- #5 and #6: repository selection and settings intentionally stat directories
  selected by the authenticated local owner. Catalog authorization precedes
  discovery reads; configured roots reject filesystem roots and enforce
  canonical containment.
- #8: `HasFile` probes existence/type for known scanner names after secret-name
  and containment checks. Content reads use rooted bounded `repositoryfile.Read`.
- #14: the empty cookie with negative MaxAge deletes a legacy cookie; it issues
  no bearer secret. Every HTTP/WS request still requires origin-scoped proof.

### Issue disposition and remaining upstream work

Closed 17 obsolete issues with evidence in their bodies: #22–#31 are withdrawn
GTK3 maintenance advisories; #33–#37 reference absent `unic-*` packages; #42
already resolves patched event-listener 5.4.2; #49 already resolves patched
rustls 0.23.46. Issue #54 is repaired by this source change and remains tied to
its pull request until that change reaches the default branch.

Five issues remain open with current dependency paths and concrete next steps:

- [#32](https://github.com/dcuellar322/envarium/issues/32): proc-macro-error 1.0.4
  remains a GTK/glib build dependency; no patched compatible release exists.
- [#38](https://github.com/dcuellar322/envarium/issues/38): GLib 0.18.5 remains
  affected by VariantStrIter unsoundness. No use was found in product source or
  inspected consumers; the published fix starts at incompatible GLib 0.20.
  This reachability assessment does not remediate the dependency.
- [#51](https://github.com/dcuellar322/envarium/issues/51),
  [#52](https://github.com/dcuellar322/envarium/issues/52) and
  [#53](https://github.com/dcuellar322/envarium/issues/53): standalone D-Bus
  crates moved into zbus 6. Current stable notification/single-instance plugins
  and notify-rust still require zbus 5; a forced major override is incompatible.

No advisory ignore or dependency-alert dismissal conceals these five constraints.
Fresh RustSec reports zero vulnerability-class entries and exactly these four
maintenance warnings plus the GLib soundness warning.

Go's module inventory also retains GO-2026-5932, the unmaintained OpenPGP
package within x/crypto. Envarium does not import OpenPGP; govulncheck reports
zero affected imported packages and zero reachable vulnerable symbols. This
module-only notice has no patched version and is not treated as an executable
product vulnerability or hidden with an ignore rule.

### Verification

Patched frozen installation and npm audit pass with zero advisories at every
severity. Frontend lint/typechecking and 93 tests pass. Full site quality passes:
45 tests, zero Astro diagnostics, production build and content/build validation.
Rust formatting, strict Clippy and all 22 tests pass. Focused Go security and
compatibility suites and the real-PTY literal-argument regression pass.

The previous macOS CI failure was `hdiutil: create failed - Resource busy` after
successful compilation. Its targeted hosted retry passes app/DMG packaging;
no product change or weakened packaging gate was needed.

The final Go dependency graph passes `go test -p 2 ./...`,
`go test -race -p 2 ./...`, `go vet ./...` and GolangCI-Lint with zero issues.
The current vulnerability scan reports zero affected imported packages and zero
reachable vulnerabilities; only the unused OpenPGP module notice remains.
`make generate-check site-generate-check fmt-go-check`, frontend formatting,
architecture/repository checks and the empty-database migration check pass.

The initial broad local run overlapped resource-heavy suites: helper-process,
operation and Firefox startup checks timed out under severe machine load.
Stopped overlapping runs and repeated Go checks with bounded build parallelism;
the clean unit/race results above are from those reruns. Assertions, timeouts,
visual tolerances and product polling intervals were not relaxed.

The isolated browser rerun passes all six application journeys, including real
native-process and Compose lifecycle flows, and all 17 application visual
comparisons. All seven site visual comparisons pass. The focused Firefox axe
selection reports six intentional skips because axe checks target Chromium;
these are not counted as Firefox validation. The supported Firefox publication,
search-index and navigation behavior test passes separately. No screenshot
baseline changed.
The first full 304-case site browser attempt was stopped under overload; the
complete browser matrix is delegated to the exact-revision hosted site job.

Full hosted workflow results for the exact repair revision are tracked on
[PR #55](https://github.com/dcuellar322/envarium/pull/55). Signed release
qualification and the five upstream constraints remain separate from these
source repairs.

Candidate `make desktop-build` passes on Intel macOS, producing the debug app
and DMG with the patched Go sidecar and Tokio dependency. This is packaging
verification, not a signed release or replacement of the installed application.

The first hosted macOS adapter run caught a race in the new regression fixture:
the echo child could exit before the master read its output. The fixed fixture
prints its literal argument and waits for an explicit acknowledgment before
exiting, while the parent drains the PTY through EOF before waiting for exit.
Product PTY behavior and the literal-argument/no-side-effect assertions are
unchanged. The synchronized fixture passes 30 race-enabled repetitions, its
owning package suite, vet and strict lint.

## 2026-12-28 dependency and workflow maintenance

This slice addresses Phase 18's security review and CI compatibility criteria.
The starting revision was `c94857e1ebc6b4b6615c241d49ad6af8d73e2e0a`.
GitHub disabled Security and Nightly CLI snapshot after 60 days of inactivity.
Both workflows were re-enabled and their states verified through GitHub.

The [December 28 Security run](https://github.com/dcuellar322/envarium/actions/runs/52363457469)
and a repeat audit on the starting lockfile reported 24 JavaScript advisories.
After the update, the frozen install passes the strict ten-day age policy,
the peer check passes, and `pnpm audit --audit-level low` reports zero known
vulnerabilities. The upgraded versions addressing the critical cross-spawn
and Vite advisories already meet the age requirement. The old age exceptions
have expired and the strict global policy remains enabled.

The refresh includes compatible JavaScript, Go, and Rust updates, pinned
language and build tools, GitHub Actions, the Playwright CI image, and fixture
dependencies. The release-time comparison used the registry timestamps and a
ten-day cutoff. TypeScript and type-fest retain the existing compatibility pins.
The updater uses the published Tauri plugin with the patched ZIP major.
Prettier stays on the latest 3.9 patch to preserve the existing formatting.
Go age stays on 1.3.1 to preserve the existing X25519 API compatibility.
The desktop lock retains the previously locked field-offset 0.3.6 because
the older non-yanked release introduced a vulnerable memoffset dependency.
The new field-offset release has not reached ten days.

RustSec flagged six vulnerability entries in the starting desktop lockfile.
The refreshed graph clears the cookie, serde_json, and URL advisories.
The project owner approved a ten-day release-age exception for
RUSTSEC-2026-0724. The exception covers `zbus 5.19.1` and its matching
`zbus_macros 5.19.1`, both published on December 28, 2026. The Linux
dependency tree resolves the notification and single-instance plugins to
the patched zbus 5 release. RustSec reports zero vulnerabilities on the
resulting lockfile.

Verification includes Go unit tests, vet, vulnerability scanning, and
the empty-database migration check, plus web and site lint, type checks,
unit tests, and production builds. Site build validation passes.

The upgraded axe check identified two sidebar names that omitted visible text.
The brand link now includes its tagline and the Projects link takes its name
from its label and count. Compact navigation keeps the Projects label
available to assistive technology. The existing browser accessibility check
passes with the refreshed dependency.

Linux CI exposed two stable two-pixel page-height changes with the refreshed
browser stack. The port registry and telemetry consent captures matched
across all three attempts in the
[browser run](https://github.com/dcuellar322/envarium/actions/runs/52375793869/job/162003347342).
The reviewed Linux baselines use those CI captures and retain the existing
visual thresholds.
