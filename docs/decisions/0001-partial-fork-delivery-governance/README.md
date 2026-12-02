# 0001 — Partially adopt organization delivery contracts for the Go fork

- **Status:** PROPOSED
- **Date:** 2026-12-02

## Context

[verjson-cli #448](https://github.com/verJSON/verjson-cli/issues/448) tracks delivery of the shared team-coding proxy client kit. [CLIProxyAPI PR #1](https://github.com/verJSON/CLIProxyAPI/pull/1) carries the Go continuation guard. The fork owns `main`, has no `dev` branch, and currently has Actions disabled. Upstream workflows redirect `main` PRs to `dev` and publish on tag pushes. The organization currently has no reusable Go CI caller.

## Decision

- Use partial adoption with `verjson-stack=none` and `verjson-node-floor=disabled`. Leave `verjson-core-checks` and `verjson-merge-admission` unset. The enforced core checks select an organization workflow for supported deterministic stacks. The Go gate belongs in the fork’s `main` ruleset.
- Keep the fork’s unmatrixed `Go test and build` job on an ephemeral GitHub-hosted runner with read-only repository access. It runs `go test ./...` on the checked-out tree before refreshing the upstream models catalog and running the existing Linux and Solaris builds. Require the exact check context emitted by that job, bound to the GitHub Actions App ID verified from the check run.
- Generate the changelog workflow, standalone contract gate, renderer, ADR index tooling, CODEOWNERS, contract test, and release caller from [published v5.0.0](https://github.com/verJSON/.github/releases/tag/v5.0.0) at `d112b30f0d2bd448a28a57f3ff44df7877dc0a8c`. The snapshot caller uses the Go verification hook and dispatches an ordinary changelog release with zero assets. Actual release operation requires separate approval, the reviewed main-only `release-app` environment and dedicated App authorization, and an explicit version. Authenticated snapshot handoff under organization ADR 0324 remains on hold.
- Keep approval authority with the applicable independent human and code-owner reviewers. Preserve the ARB decision, relevant review receipts, and the exact-head authorization assertion in the delivery record. Verify applicable human, code-owner, and latest-push approval again on the current head before promotion or merge.

## Owner activation and evidence

1. Complete independent review of this proposal and record the owner decision before changing GitHub settings. While Actions are paused, install and verify fork-owned `main` protection for pull requests, the applicable independent approval and latest-push review, stale-approval dismissal, deletion, and non-fast-forward updates. Keep direct-write and bypass authority controlled. Confirm generated CODEOWNERS membership has write access and the file is on `main` before relying on code-owner enforcement.
2. Before global Actions enablement, inventory the live default branch workflows by path and workflow ID. Disable each inherited workflow outside the initial allowlist by its reviewed ID, including `auto-retarget-main-pr-to-dev.yml`, `agents-md-guard.yml`, `pr-path-guard.yml`, `release.yaml`, and `docker-image.yml` while their old definitions exist on `main`. Selectively admit the Go and generated changelog PR workflows. Keep publication disabled, including the new dispatch-only caller once present on `main`. Where GitHub cannot verify a safe pre-enable state, keep Actions paused and obtain a reviewed bootstrap path.
3. Land the bootstrap through the reviewed protected PR path. Observe successful, non-skipped Go and changelog checks on a real ready PR against the new base. Record its head SHA, workflow run and job IDs, check contexts, and producer App IDs. Install the App-bound Go requirement only after observing its context. Set `changelog-contract=adopted` only after confirming the hosted generated-artifacts check. Update `verjson-actions-state` from any explicit pause and recheck effective `main` rules, including the fork-owned PR floor. Missing or unreadable evidence pauses promotion.
4. Bring PR #1 onto the new base and migrate its legacy `NEXT.md` entry to a valid `NEXT/` fragment under the new contract. Promote only after the Go requirement is active and the current PR head has a successful check that ran the continuation guard tests, all required changelog checks, and the applicable exact-head approvals. Recheck these on each new head. Keep the reviewed authorization assertion and evidence with the issue and PR.

The Go job proves the exercised tests and builds. Team-coding proxy behavior, client-kit publication, and runtime deployment require their own evidence under verjson-cli #448.

## Standards grounding

The [GitHub work-start anchor](https://github.com/verJSON/verjson-cli/issues/448#issuecomment-7348990699) verified as eligible at `2026-12-02T14:42:03Z`. The installed catalog is `VerJSON/verjson-docs/governance/architecture-review-context.json` at `bb94a8c83eb48c4e84b46d4910a6394f598f2337`. All selected sources resolved with zero gaps at these commits.

| Source repository | Commit |
| --- | --- |
| `VerJSON/.github` | `ae13b6e1341070d4a2c379646c3aa2934eeab2bc` |
| `VerJSON/verjson-agents` | `dbc28406ce3827afb16264f0a533f44df707ac90` |
| `VerJSON/verjson-docs` | `bb94a8c83eb48c4e84b46d4910a6394f598f2337` |
| `VerJSON/agile-ai-manifesto` | `15d91cb19be0b3889165b7a7ca7bb905afbcd831` |

The shared owner-account anchor establishes publication timing. Per-agent identity attestation and ARB approval are pending.
