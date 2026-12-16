# chrisohearn/cua: agent guide to this fork

Read this before you work in this repository. It covers only what differs from
upstream [`trycua/cua`](https://github.com/trycua/cua). For everything else, the
upstream docs listed in [Upstream docs that stay authoritative](#upstream-docs-that-stay-authoritative)
apply unchanged.

## Why this fork exists

- **Contribution fork.** Chris (`chrisohearn`) has pull-only access to `trycua/cua`.
  Every upstream pull request opens from a branch here.
- **Stock upstream hosts.** Workstations run stock upstream `cua-driver-rs`
  releases rather than a custom fork build. Historical host-build state is
  archived at `archive/fork-main-20261031` and
  `archive/host-hyprland-seat-lifetime-20261215`.
- **Not a long-lived variant.** On 2026-10-31 `main` was reset to mirror
  `trycua/cua` `main`. `main` equals upstream plus this guide and our trimmed
  `AGENTS.md` (`<!-- fork:start -->`…`<!-- fork:end -->`).

## Divergence from upstream

Check current divergence directly:

```bash
git remote add upstream https://github.com/trycua/cua.git   # once; fetch-only
git remote set-url --push upstream DISABLED                 # never push upstream directly
git fetch upstream main && git fetch origin
git log --oneline upstream/main..origin/main                # fork-only commits on main
git diff --stat upstream/main...origin/main
gh pr list -R trycua/cua --author chrisohearn --state open  # our upstream PRs
```

### On `main`

Only docs: `FORK.md` and `AGENTS.md` (trimmed for fork use with the `<!-- fork:start -->`…`<!-- fork:end -->` block).
No product or config file differs from upstream (legacy fork commit `apps/cua-spaces-web/e2e/parity.spec.ts` from fork #25 stays untouched unless reconciled).

### Open upstream PRs

| PR | Fork branch | What it fixes |
| --- | --- | --- |
| [trycua/cua#6254](https://github.com/trycua/cua/pull/6254) | `origin/upstream/keyvault-upsert-commit-cleanup` | Keyvault keeps payloads consistent when a batch commit fails. |
| [trycua/cua#9667](https://github.com/trycua/cua/pull/9667) | `origin/fix/cua-driver-bounded-semantic-fallback` | Caps `DOM.getDocument` fallback on unresponsive or oversized pages at one bounded depth-8 read. |

Previously retired/merged upstream PRs: `#5387` (`#8153`), `#6253` (`#6495`/`#7390`/`#8738`), `#6255` (`#7865`), `#6338` (`#8340`); `#4931`, `#4934`, and `#6256` were closed when retiring the custom host build.

### Fork repository settings

- **Scheduled workflows are disabled** (51 of them, via the API). Why: upstream's
  nightlies and image rebuilds burned fork compute and made GitHub disable Actions
  on this fork on 2026-10-31. Push and pull-request workflows stay enabled,
  except the next three.
- **Three upstream-credential workflows are disabled** (via the API, 2026-11-03).
  They can only fail here because the fork lacks upstream's credentials, so their
  red runs carry no signal:
  - `release-on-merge.yml` and `release-please.yml`: no `RELEASE_APP_ID` app secret.
  - `cd-docs-pin-dispatch.yml`: upstream's AWS OIDC role refuses the fork.

  Leave other push and pull-request workflows enabled. Their failures on the fork
  are real test results. Fork issues opened by `report-schedule-failure` for an
  image workflow belong upstream once the fork's `main` matches upstream; fork
  issue #11 was closed for that reason, and upstream tracks it in trycua/cua#4806.
- **Issues are enabled.** Upstream issues stay on `trycua/cua`; fork issues track fork-only work.
- **Extra branches & tags:** `archive/fork-main-20261031` (old fork `main`, keep);
  `archive/host-hyprland-seat-lifetime-20261215` (retired host-build tag, keep);
  `image-doctor-ledger` (Image Doctor evidence that CI reads, keep in sync with
  upstream's); `cla-signatures` (copy of upstream's CLA bot branch).

## Sync from upstream

`main` is upstream plus `FORK.md` and our trimmed `AGENTS.md`, so sync by merging, never by resetting.
Push a clean sync merge straight to `main`; it adds no fork content, so it needs no PR.
Any change to fork content, such as this guide, goes through a PR.

```bash
git fetch upstream main && git fetch origin main
git switch -c sync/upstream-$(date +%Y%m%d) origin/main
git merge --no-edit upstream/main
git diff --stat upstream/main          # verify only fork docs differ
git push origin HEAD:main
```

- Do not use `gh repo sync --force` or the "Discard commits" button. Both drop `FORK.md`.
- `AGENTS.md` may conflict on sync. Keep relevant upstream changes and re-append
  the `<!-- fork:start -->`…`<!-- fork:end -->` block at the end.
- After every push to `main`, disable any scheduled workflow GitHub newly registered.
  The first command must print nothing:

```bash
gh api --paginate 'repos/chrisohearn/cua/actions/workflows?per_page=100' \
  --jq '.workflows[] | select(.state=="active") | .path' |
  while read -r p; do git show origin/main:"$p" 2>/dev/null | grep -q '^\s*schedule:' && echo "$p"; done
gh workflow disable <workflow-file-name.yml> -R chrisohearn/cua    # for each path printed
```

## Working rules for this fork

- **Fork-only work** (this guide, fork settings): open the PR against `chrisohearn/cua` `main`.
- **Product fixes:** branch from `upstream/main` and push to `origin`. Open the PR on
  `trycua/cua` with `--head chrisohearn:<branch>`. This overrides upstream `AGENTS.md`'s
  "push in the canonical repository" default, because we lack write access there.
- **Keep upstream files as they are.** Do not restructure upstream docs; every sync would conflict.
  Put fork notes in `FORK.md`.
- **Follow upstream rules for upstream PRs:** Conventional Commit titles, contributor
  authorship, and the security process in `.github/SECURITY.md`.

## Upstream docs that stay authoritative

| Read when… | File |
| --- | --- |
| choosing where work starts, PR titles, release labels, CLA | `.github/CONTRIBUTING.md` |
| polling or selecting upstream work | `docs/contributing/MAINTAINERS.md` |
| finding which component owns a path or toolchain | `docs/contributing/Development.md` |
| choosing test commands or CI workflows | `docs/contributing/TESTING.md`, `.github/workflows/README.md` |
| running pre-push checks | `scripts/ci/prepush.sh` (`--fast` for docs-only) |
| changing Cua Driver behavior | `libs/cua-driver/README.md`, `libs/cua-driver/docs/test-harnesses-guide.md` |
| using browser tools (profiles, consent) | `libs/cua-driver/rust/Skills/cua-driver/BROWSER.md` |
| working on Linux, X11 or Wayland support | `libs/cua-driver/rust/Skills/cua-driver/LINUX.md` |
| running the desktop E2E matrix | `scripts/ci/README.md` ("Desktop runners") |
| suspecting a vulnerability | `.github/SECURITY.md` (private reporting only) |
