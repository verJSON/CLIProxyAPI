---
date: 2026-12-02
id: 20261202T144203Z
impact: patch
title: Prepare protected delivery for the Go fork
---

Run the Go suite before building ready pull requests to `main`; defer draft work and cancel superseded or converted-to-draft runs. Adopt the pinned changelog contract and replace inherited release automation with a dispatch-only changelog release caller. Record the activation steps and required review in [ADR 0001](../docs/decisions/0001-partial-fork-delivery-governance/README.md).

Related work is tracked in [verjson-cli #448](https://github.com/verJSON/verjson-cli/issues/448) and [CLIProxyAPI PR #1](https://github.com/verJSON/CLIProxyAPI/pull/1).
