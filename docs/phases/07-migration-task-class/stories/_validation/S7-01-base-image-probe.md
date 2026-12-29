# Validation report — S7-01 BaseImageProbe

**Validated:** 2026-12-29 05:54 UTC

**Validator:** phase-story-validator (three independent critics and one inline critic)

**Verdict:** RESCUE

## Context and verdict

S7-01 aims to discover Dockerfiles, parse and classify each FROM, and provide per-stage immutable digests to migration consumers using the existing probe and cache interfaces. Phase 7's architecture also calls for per-FROM resolution, but the actual Phase 2 capability accepts a repository root and resolves the built image. The proposed goal cannot be implemented faithfully under the story's frozen-interface and net-new-files-only constraints. The Amendment A sequencing note additionally creates a dependency cycle. These require architectural and sequencing decisions, not a silent change to acceptance criteria. The story is unchanged; this report marks the validation completed, not implementation readiness.

## Findings by critic

### Coverage

- **BLOCK:** A repository-level resolver cannot establish distinct stage digests for a multi-stage Dockerfile. Calling it with a fabricated path does not create an image-reference resolver; no evidence supports attributing the returned digest to a particular FROM.
- **HARDEN:** Cover multiple files and ordered stages, no Dockerfiles or no FROM, ARG defaults and unresolved embedded substitutions, platform flags and references to earlier stages, resolver failure or invalid output, mixed good and malformed files, and deterministic output. Explicitly define confidence for unknown and scratch stages.
- **HARDEN:** Classification examples mismatch their own inputs: the Alpine tag expression misses `node:18-alpine`, and generic `*-slim` need not mean Debian. Require positive and negative examples and explicit precedence.

### Test quality (inline)

- **BLOCK:** AC-10 says to use `pytest.raises(BaseException)` to prove no exception escapes; it asserts the opposite. Test actual output and warning on the failure path, and include a valid file alongside the malformed one.
- **HARDEN:** AC-5 limits `_classify_from` to one `if` while its outline contains two early returns. An AST count does not prove classification or extension works. Exercise rule selection, precedence, false positives, and addition of a rule for an existing kind.
- **HARDEN:** AC-6 checks serialized values against `UnknownReason.__members__`, which contains member names. Check the actual serialized values and the reason/kind invariant for every variant. Registry tests must use the real default registry and its entry shape, with isolation; JSON goldens belong to S7-03 and cannot serve as an available S7-01 test.

### Consistency

- **BLOCK:** The Amendment A note says Steps 13–15 must precede this story, while the stories' dependency graph leads from S7-01 through S7-03 to S13 and then S15. An owner must reconcile the dependency graph before implementation.
- **BLOCK:** `src/codegenie/cache/keys.py` calls `image_digest_resolver(snapshot.root)` for one repository-level special token. The story's `repo.root / dockerfile_path / from_image` call invents a different contract, and the existing token cannot establish per-stage pin invalidation. The default `Probe.cache_key` is a stub; the cache coordinator uses the separate cache-key implementation.
- **HARDEN:** S7-04 owns the parser dependency, yet S7-01 requires it in CI. Set a feasible dependency/landing order after checking the graph; a local-only install is not a CI solution. Reconcile the probe name and taxonomy against the architecture, actual registry, and schema before execution.

### Design patterns

- **BLOCK:** An explicit, typed per-image resolution boundary and cache identity would require an authorized design/ADR change or another agreed mechanism; the existing repository-root port must not be repurposed. The per-stage evidence must remain distinguishable from the built-image digest.
- **HARDEN:** Keep classification pure and parsing/IO at the boundary; separate repository, tag and digest inputs and use explicit precedence. A rule for an existing kind can be added to the catalog, whereas a new kind also changes the closed type and schema; do not claim one row suffices for both.
- **HARDEN:** Preserve unknown/error states explicitly and test observable outputs rather than relying on AST shape as a substitute for behavior. Do not introduce speculative plugin machinery.

## Research and conflict resolution

No external research was required: the conflict is established by the repository's existing interfaces and dependency graph. Consistency takes precedence over the desired per-stage behavior. The architecture describes that behavior but does not make the current resolver capable of it; inventing a new port or weakening provenance guarantees would exceed this validator's authority.

## Edits applied

None to the story. This report records the completed validation and the unresolved blockers.

## Recommended next step

Reconcile the Phase 7 architecture/ADR with the Phase 2 resolver and cache contract, including a sound per-FROM resolution and invalidation mechanism, then repair the Amendment A dependency order. Re-run `phase-story-writer` for S7-01 and validate the rewritten story before execution; address the test and catalog findings above during the rewrite.
