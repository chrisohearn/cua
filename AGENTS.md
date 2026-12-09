# Repository agent guidance

## Architecture & layout

[`Development.md`](docs/contributing/Development.md) maps components to paths and toolchains;
[`TESTING.md`](docs/contributing/TESTING.md) maps them to test commands and CI workflows.

- `libs/cua` (SDK, `cua` CLI, `cua daemon`) is the only client library. `cua-sdk` is its
  UniFFI export crate for the client SDK; `cua-spaces-ffi` is the separate UniFFI library for
  the Spaces app. Generated bindings, the Spaces manifest, and bundled skills carry `--check`
  drift gates.
- `libs/cua-spacesd` is server-only and runs inside sandboxes. Client code goes in `libs/cua`;
  the driver depends on `libs/cua`, never the reverse. All input goes through `cua-driver`.
- `.proto` files in `libs/cua/proto` are the contract: keep changes additive and pass
  `buf breaking`.
- Sandboxes are daemon-agnostic: lifecycle and readiness must not assume `cua-spacesd` or
  another in-guest service.
- Tests starting VMs, containers, or real host input are opt-in (off by default) and clean
  up what they create.

## Build & test commands

- Pre-push check: `scripts/ci/prepush.sh` (`--fast` for docs-only changes)
- Host Cua Driver build (`PATH="$HOME/.cargo/bin:$PATH"`, from `libs/cua-driver/rust`):
  `cargo build --locked -p cua-driver -p cursor-theme-cli --release --features cua-driver/portal-input`
- Focused hermetic driver tests (from `libs/cua-driver/rust`):
  - `cargo test --locked -p cua-driver-core --lib browser::`
  - `cargo test --locked -p platform-linux --features portal-input --lib browser_setup_ui`
- CI script suite (from `.github/scripts`): `pytest tests/`

## Cross-platform Cua Driver contract

Treat user-visible Cua Driver behavior as a cross-platform contract: keep shared state,
geometry, timing, and protocol semantics in the common crates whenever possible, and keep
macOS, Windows, X11, and Wayland adapters thin. Add focused per-platform coverage, and
surface unsupported OS or compositor limits explicitly instead of substituting misleading
behavior.

## Cua Driver test ownership & desktop E2E

- **Hermetic unit/contract suites:** plain `cargo test` runs against the testkit's isolated
  home with no real input, clipboard, window, or per-user host state (clipboard round trips
  require `CUA_TEST_ALLOW_CLIPBOARD=1`).
- **One owner per contract:** put each contract test at the strongest boundary that can observe
  it and remove weaker duplicates. Assert exact refusal codes or errors. Never add test-only
  hooks, switches, or injectors to shipped code. CI runs whole crates/binaries rather than
  hand-maintained module filters.
- **Desktop E2E placement:** put desktop-bound suites in `cua-driver-e2e` or mark them
  `#[ignore]`; every ignored test must be selected by a canonical runner or listed with a
  reason in `libs/cua-driver/tests/manual-e2e-allowlist.txt` (enforced by
  `.github/scripts/tests/test_cua_driver_e2e_inventory.py`).
- **E2E cadence:** iterate with focused unit/contract tests and PR CI; run the full desktop
  E2E matrix ([test harnesses guide](libs/cua-driver/docs/test-harnesses-guide.md#the-short-version),
  [CI runner guide](scripts/ci/README.md#desktop-runners)) once on the candidate SHA before
  merge (non-executable or docs-only diffs afterward don't invalidate prior desktop evidence),
  then run a short main-branch smoke after merge. Keep hosted Linux X11, Nix, and
  compositor-specific Wayland lanes separate, and do not assume hosted Windows runs in Session 0.

## Contributions, releases & security

- Follow [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md) (authorship preservation,
  `Salvaged from #<pr>` / `Co-authored-by` trailers with GitHub-linked emails, Conventional
  Commit release titles, `no-release` rules, and CLA),
  [`MAINTAINERS.md`](docs/contributing/MAINTAINERS.md) (and
  [`.agents/skills/poll-github-work/SKILL.md`](.agents/skills/poll-github-work/SKILL.md) when
  polling), [`rfcs/README.md`](docs/rfcs/README.md), and
  [`.github/SECURITY.md`](.github/SECURITY.md) (private vulnerability reporting only).
- Push branches directly in the canonical repo when you have write access; use a fork only
  when write access is absent (see `FORK.md` below for `chrisohearn/cua` vs `trycua/cua`).
  Keep progress in the PR description instead of noisy status comments, and update the PR
  title before ready or merge if scope or release impact changes (`CI: Release metadata`).
- **Component release resolution:** Cua releases components independently (e.g.,
  `cua-driver-rs-v*`). Never infer shipped versions from GitHub's repo-wide `/releases/latest`
  badge; inspect the component's canonical installer, tag prefix, baked/override version
  precedence, and release assets instead.

<!-- fork:start -->
This is `chrisohearn/cua`, a fork of `trycua/cua`. It is the head repository for our upstream PRs and the source of the Cua Driver build behind this Omarchy host's daemon and agent desktop.
Read [`FORK.md`](FORK.md) before working here: it covers what differs from upstream, how to build, install and verify our build, and how to sync.
<!-- fork:end -->
