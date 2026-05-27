# Orca Behavior and Functionality Roadmap (Planning Only)

This document focuses on product behavior, usability, and operational robustness.
It is planning-only and does not represent implemented changes.

## Guiding Principles

1. Preserve existing public API where possible.
2. Prefer additive improvements over breaking changes.
3. Improve observability and error clarity before adding major new features.
4. Keep iteration workflows predictable and reproducible.

## Now (High Value, Low-Medium Risk)

### 1) Deterministic pipeline execution diagnostics

- Goal: Make run behavior easier to debug and trust in long simulations.
- Scope:
  - Add structured run summaries per iteration and per step.
  - Include timings, touched tables, and cache-hit/cache-miss counters.
  - Provide a quiet/default mode and an explicit verbose mode.
- Effort: Medium
- Risk: Low

### 2) Better error surfaces for table/column dependency failures

- Goal: Replace ambiguous failures with actionable errors.
- Scope:
  - Improve messages when tables, columns, or injectables are missing.
  - Include nearest dependency context in failure messages.
  - Standardize exception types for dependency-resolution failures.
- Effort: Medium
- Risk: Low

### 3) Safer table writes and overwrite behavior

- Goal: Prevent accidental data loss during output persistence.
- Scope:
  - Add explicit overwrite policy flags.
  - Add dry-run mode for write targets.
  - Emit clear pre-write summary of keys/paths that will be written.
- Effort: Small-Medium
- Risk: Low

## Next (Medium-Term Behavior Enhancements)

### 4) Explicit simulation state snapshots and rollback points

- Goal: Improve resilience in long runs and experiment reproducibility.
- Scope:
  - Add optional checkpoint hooks at iteration boundaries.
  - Support restoring from named checkpoints.
  - Track metadata needed for reproducible reruns.
- Effort: Medium-High
- Risk: Medium

### 5) Dependency graph introspection API

- Goal: Help users understand why a value is computed and what it depends on.
- Scope:
  - Add read-only APIs to inspect upstream/downstream dependencies.
  - Expose table-column lineage for merged outputs.
  - Include human-readable explanation helpers for debugging.
- Effort: Medium
- Risk: Medium

### 6) Explicit DAG model and APIs (opt-in)

- Goal: Introduce a first-class DAG representation to support introspection and incremental recomputation.
- Scope:
  - Add an internal DAG representation for table, column, injectable, and step dependencies.
  - Provide read-only APIs to inspect nodes, edges, topological order, and transitive dependencies.
  - Add cycle detection and clear validation errors during registration.
  - Keep existing behavior as default while exposing DAG APIs as opt-in.
- Effort: Medium-High
- Risk: Medium

### 7) Configurable merge conflict strategy

- Goal: Make merge behavior explicit when column names collide.
- Scope:
  - Add named conflict policies (fail, suffix, keep-left, keep-right).
  - Emit warnings or errors based on selected strategy.
  - Improve merge diagnostics for nested broadcasts.
- Effort: Medium
- Risk: Medium

## Later (Higher Impact, Requires Careful Design)

### 8) Instance-scoped runtime (optional alternative to global registries)

- Goal: Enable multiple independent model contexts in one Python process.
- Scope:
  - Introduce opt-in runtime context object.
  - Keep compatibility layer for existing global-style usage.
  - Migrate internals incrementally.
- Effort: High
- Risk: High

### 9) Incremental recomputation controls

- Goal: Recompute only what changed after step mutations.
- Scope:
  - Track invalidation at table/column granularity.
  - Allow explicit invalidation policies per step.
  - Provide correctness-first mode and performance mode.
- Effort: High
- Risk: High

### 10) Pluggable storage backends for output and checkpointing

- Goal: Support larger workflows and different deployment environments.
- Scope:
  - Abstract write/read persistence contract.
  - Start with current backend compatibility mode.
  - Add optional adapters for additional formats/backends.
- Effort: High
- Risk: High

## Success Metrics

1. Fewer user-reported debugging issues around dependency resolution.
2. Reduced accidental overwrite incidents in write workflows.
3. Improved run-time transparency in medium/large iterative simulations.
4. No unintended API regressions in existing test-covered behavior.

## Proposed Sequencing

1. Deliver Now items first in small patches.
2. Land introspection and explicit DAG APIs before merge strategy and snapshot/rollback.
3. Prototype instance-scoped runtime behind an opt-in flag before broader adoption.

## Hamilton Adapter Plan (Phase 0 / Phase 1)

This plan defines how to use Hamilton as an opt-in DAG engine without replacing Orca runtime behavior.

### Phase 0: Design and Compatibility Contract

- Goal: Define boundaries between Orca state management and Hamilton execution.
- Scope:
  - Keep Orca registries, injectables, caching scopes, and step loop semantics unchanged by default.
  - Treat derived tables/columns as Hamilton nodes through an adapter layer.
  - Treat mutating steps as orchestration boundaries (outside DAG execution path).
  - Define stable mapping rules from Orca concepts to Hamilton node names.
- Deliverables:
  - Adapter interface draft.
  - Backward-compatibility rules and feature flag behavior.
  - Initial failure modes and fallback strategy.

### Phase 1: Read-Only DAG and Introspection Integration

- Goal: Provide DAG introspection powered by Hamilton before enabling incremental execution.
- Scope:
  - Build Hamilton graph from currently registered Orca dependencies.
  - Expose read-only APIs for node listing, edge listing, topological order, and transitive dependencies.
  - Add cycle and missing-dependency validation with actionable errors.
  - Add graph export hooks for docs/debugging.
- Deliverables:
  - Opt-in DAG builder.
  - Introspection API surface.
  - Validation/reporting output format.

### Phase 2: Incremental Recompute Pilot (Opt-In)

- Goal: Use Hamilton dependency information to support targeted recomputation.
- Scope:
  - Introduce explicit invalidation inputs from Orca mutations.
  - Recompute only affected derived nodes for selected targets.
  - Provide explain mode that reports why each node was recomputed.
  - Keep a safe fallback mode that performs broader recomputation when uncertainty exists.
- Deliverables:
  - Pilot implementation behind feature flag.
  - Benchmark and correctness comparison against current behavior.
  - Rollout criteria for broader adoption.

### Non-Goals

1. Replacing Orca's current public API.
2. Forcing Hamilton as a mandatory runtime dependency for all users.
3. Rewriting imperative step mutation semantics into pure functional DAG nodes in the first rollout.

### Decision Checkpoints

1. Approve adapter interface and naming conventions before code changes.
2. Approve introspection API and validation UX after Phase 1 prototype.
3. Approve incremental recompute rollout only if correctness and performance criteria are met.

## Out of Scope (for this roadmap)

1. CI/workflow automation changes.
2. Packaging/build metadata updates not directly tied to runtime behavior.
3. Documentation redesign unrelated to behavior or usability outcomes.
