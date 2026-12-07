# Engineering factory source-only grant

This grant covers source delivery in this repository under its existing repository and owner rules. The authorized actor is the **CEW follow-up drain** and the issue lanes it starts. Read this file from the authenticated default branch before selection or source work. If it is absent or the drain's governing contract excludes this repository, stop. Removing this file from the default branch revokes this repository grant.

## Allowed actions

- Select open, unparked issues within approved scope. Record missing binary acceptance criteria and retire issues only with evidence of their disposition.
- Prepare source, tests and documentation from the fresh default branch and deliver them through a PR under the [repository guidance](../FORK.md). Follow the repository's ownership, admission and stop conditions.
- Require a completed hosted Codex review on the exact PR head, or the eligible fallback below. Also require the [grant-verify](../.github/workflows/grant-verify.yml) check when it applies, and the [ci-gate](../.github/workflows/ci-gate.yml), [contributor attribution](../.github/workflows/ci-contributor-attribution.yml) and all applicable Cua checks on the exact PR head. Hold for missing or failed required evidence or open blocking findings, including where GitHub provides no branch protection. Hand the reviewed candidate to the repository owner for merge when the owner process applies.
- When provider evidence shows that hosted Codex review could not complete because of quota or a service failure, use the [independent source-review fallback](https://github.com/Revotech-Networks/codex-engineering-workflows/blob/9af4a7edfe8551cad3671e07b97d0dd86d47e741/skills/revotech-engineering/references/judgment-contract.md#hosted-review-is-the-source-review) on the exact PR head. Record the provider failure and retain the fresh independent review on the PR as the review of record. Resolve blocking findings from any completed review. All required security review, CI, local proof, merge authority and live approval conditions still apply.

## Live work and stop conditions

- Stop for anything outside approved source scope or requiring a protected authority decision, including new dependencies, credentials, providers, destinations, privileges, spend, production data changes or an Assured implementation.
- The fork maintainer owns upstream sync and the installed build. Follow the fork guide for branch and target selection. Stop for an upstream PR, host build or install, workflow enablement, or changes to the supported sync procedure. Use the maintainer's merge process.
- When a done-check needs live evidence, leave the issue open, name the live owner on it and omit PR closing keywords. Close only after that owner confirms the result.

## Owner decisions

On 2026-12-01 Chris chose **“Include them fully”**, approving this repository for the source-only grant. Verdict `4e7e037e-0428-4c51-8e8d-02cf8e632013`.

On 2026-12-07 Chris approved, in his own T3 app (thread `87fbb347-5411-4bf2-ada5-3acd259e4fcf`, request `toolu_01Rze5xn4mu6urfHgTQw9TZV`), using an independent fallback review when hosted Codex review cannot run. This decision adds only the fallback above, under its quota or service-failure trigger. Every other condition in this grant still applies.
