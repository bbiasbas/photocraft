# Roadmap

The live product roadmap, milestone definitions, parity measurements, and current focus are maintained in [`docs/roadmap.md`](https://github.com/storytold/photocraft/blob/main/docs/roadmap.md). Menu coverage is generated into [`docs/parity.md`](https://github.com/storytold/photocraft/blob/main/docs/parity.md) by `cargo xtask parity`.

Security hardening is cross-cutting rather than a replacement for those product milestones. The current security sequence is:

1. threat model and reporting policy;
2. authenticated control sessions;
3. capability-scoped MCP/control access;
4. workspace-rooted filesystem handles;
5. request, batch, render, and connection budgets;
6. broader parser fuzzing and malicious-input regression corpora;
7. dependency policy and release SBOM/provenance.

The threat model, authenticated TCP control, workspace-rooted file access and several request and resource limits are implemented. General method scopes, remaining resource limits and audit events are still open. See [Automation security model](../automation/security-model.md) for the implementation boundary.
