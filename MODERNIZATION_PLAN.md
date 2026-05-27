# Orca Modernization Plan (Deferred)

This document captures the approved modernization plan. It is planning-only and should not be interpreted as implemented work.

## Scope and Guardrails

1. Do not modify anything under `.github/workflows/`.
2. Do not change GitHub Actions settings for this fork.
3. Focus on runtime code, logging behavior, warning scope, and tests.
4. Keep public API behavior stable unless fixing clearly incorrect behavior.
5. Use small, reviewable commits by patch set.

## Patch Set A: Core Correctness and Output Hygiene

Target file: `orca/orca.py`

### Goals

1. Remove accidental debug console output from `clear_columns`.
2. Replace noisy runtime `print` calls in `run` with logger-driven messages.
3. Fix recursive lookup so it searches all branches before raising.

### Planned Changes

1. In `clear_columns`, remove the separator and columns `print` statements.
2. In `run`, replace user-facing `print` calls with `logger.info` or `logger.debug` (consistent with existing logging approach).
3. In `_recursive_getitem`, iterate across all nested branches and only raise `KeyError` after all branches fail.

### Expected Outcome

1. Cleaner library behavior in notebooks, scripts, and downstream packages.
2. Deterministic and correct nested merge-node lookup in edge merge graphs.

## Patch Set B: Attribute Access Semantics

Target file: `orca/orca.py`

### Goals

1. Ensure missing attribute access behaves like normal Python objects.

### Planned Changes

1. Update `DataFrameWrapper.__getattr__` to convert missing-column `KeyError` into `AttributeError`.
2. Update `TableFuncWrapper.__getattr__` similarly.

### Expected Outcome

1. Better compatibility with `hasattr`, introspection, debuggers, and IDE tooling.
2. Fewer surprising `KeyError` traces from attribute lookups.

## Patch Set C: Logging API Consistency

Target file: `orca/utils/logutil.py`

### Goals

1. Make `log_to_stream(level=...)` and `log_to_file(level=...)` honor the level parameter.

### Planned Changes

1. Pass `level` through to `_add_log_handler` from `log_to_stream`.
2. Pass `level` through to `_add_log_handler` from `log_to_file`.

### Expected Outcome

1. Public logging API matches documented behavior.
2. Users can control handler-level verbosity as intended.

## Patch Set D: Warning Suppression Scope

Target file: `orca/orca.py`

### Goals

1. Avoid globally muting warnings at import time.

### Planned Changes

1. Remove module-level `warnings.filterwarnings` for `tables.NaturalNameWarning`.
2. If suppression is still needed, apply it in a narrow scope around HDF operations inside `write_tables`.

### Expected Outcome

1. Orca no longer affects global warning behavior of host applications.
2. HDF-related warning handling remains controlled where it matters.

## Patch Set E: Targeted Tests

Primary targets:

1. `orca/tests/test_mergetables.py`
2. `orca/tests/test_orca.py`

### Goals

1. Lock in correctness for recursive nested lookup.
2. Lock in `AttributeError` behavior for missing attributes.
3. Lock in logging level passthrough behavior.

### Planned Test Additions

1. Recursive lookup test that fails with old first-branch return behavior and passes when all branches are searched.
2. Missing attribute tests for both `DataFrameWrapper` and `TableFuncWrapper` asserting `AttributeError`.
3. Logging tests asserting handler levels are applied when passing `level` to `log_to_stream` and `log_to_file`.

### Expected Outcome

1. Regression protection for all behavior changes in this plan.
2. Safer refactoring path for future maintenance.

## Validation Plan (Local Only)

1. Run unit tests for Orca package.
2. Verify there are no new diagnostics in changed files.
3. Smoke-check a small `run` call path to confirm logging output is controlled and no stray prints remain.

## Commit Plan

1. Commit 1: Core correctness and print-to-logger cleanup in `orca/orca.py`.
2. Commit 2: Logging API passthrough in `orca/utils/logutil.py`.
3. Commit 3: Tests for recursion, attribute semantics, and logging behavior in `orca/tests/test_mergetables.py` and `orca/tests/test_orca.py`.
4. Commit 4: Warning-scope adjustment in `orca/orca.py`, if still needed after tests.

## Definition of Done

1. No edits under `.github/workflows/`.
2. All new/updated tests pass locally.
3. No accidental console prints in `run`/`clear_columns` path.
4. `_recursive_getitem` handles multi-branch nesting correctly.
5. Missing attribute access raises `AttributeError` consistently.
6. `log_to_stream` and `log_to_file` honor level arguments.
