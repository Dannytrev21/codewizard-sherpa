# Validation report — S7-02 ShellInvocationTraceProbe

**Date:** 2026-12-29

**Verdict:** **RESCUE** — the runtime evidence and sandbox integration contracts need architectural resolution before this story can be safely rewritten or implemented. The story remains unchanged.

## Context brief

Step 7 adds a plugin-local, heavy, last-running probe to observe shell execution inside a Phase 5 sandbox, producing evidence for the distroless migration gates. Phase 7 ADR-0002 requires both a builder-stage build and a short container boot, observed via the sandbox's host-side tracing; ADRs 0003, 0005 and 0015 constrain role, placement and tooling. S6-02 and S6-03 describe the upstream role and integration contracts; S7-03 and S10-04/05 consume the resulting slice. Phase 7 ADR-0027 requires content-cache reuse.

## Findings

### Coverage — block

The story's exact command builds the builder stage only. ADR-0002's decision requires a short container boot too. An exec-form build followed by a shell-based runtime entrypoint is a counterexample: a zero build trace cannot establish the claimed runtime precondition. Even a short boot observes only exercised paths, not every possible runtime invocation. The architecture must define the observation lifecycle, coverage and safe gate interpretation before the acceptance criteria can specify success.

### Consistency — block

The checked-out tree has no `src/codegenie/sandbox/`, and `ProbeContext` has no `sandbox_client`. S6-02 and S6-03 have not landed; their validation reports identify a spec-based sandbox API and `SandboxRun.trace_path`, not the story's assumed `spawn(workspace=..., command=...)` returning parsed `ShellTrace`, digest and the named exceptions. The producer, parser, trace completeness signal, image digest and failure contract are unresolved. ADR-0002 also assumes host eBPF observation across the VM boundary; its ability to observe guest processes on each supported backend needs evidence, not a stub. The existing cache token resolves one repository-root image digest and inherits the unresolved per-image/cache scope recorded in the S7-01 validation report.

### Test quality — harden after contract resolution

Canned stubs only prove conversion of invented values, not compatibility with the sandbox port or real observation. A contract test should use the actual upstream types and verify all arguments; a supported-backend integration test should demonstrate build and startup observations with positive and negative controls. Successful build with unavailable, incomplete or failed tracing must not be reported as high-confidence observed zero. AC-12's proposed `pytest.raises(BaseException)` usage does not prove that no exception escapes; call normally and check the returned failure output. Test nonzero exits and typed failures separately, and verify count, order and fields against the full trace.

### Design patterns / isolation — harden after contract resolution

Keep sandbox execution behind the established typed port, with trace interpretation as a pure transformation and explicit unavailable evidence; avoid constructing a second sandbox abstraction. The proposed dotted-name blacklist plus a spawn-presence check does not establish its claim to reject every host execution path: aliases, imported helpers and indirect dispatch can evade it. ADR-0002 itself acknowledges structural-fence limits. Define the enforceable boundary and its limitations, then include alias/helper bypass mutations and benign controls. AC-13's two-ID set also conflicts with AC-15's required third ID.

## Resolution and next action

Consistency takes priority over local test or design hardening. Phase architecture and sandbox owners should specify and verify the VM observation mechanism, startup lifecycle and completeness semantics, reconcile Phase 5/S6 interfaces and cache identity, and align downstream gates. Then re-run the story writer and validator. No research was needed; the blocking evidence comes from repository source and design documents. No implementation or story edits were made.

**Review sources:** story S7-02; Phase 7 architecture, ADRs 0002/0003/0005/0015/0027; S6-02 and S6-03 and their validation reports; S7-01 validation; `src/codegenie/probes/base.py` and `src/codegenie/cache/keys.py`. Four critic lenses were reviewed, with coverage and test quality independently delegated and consistency/design jointly delegated.
