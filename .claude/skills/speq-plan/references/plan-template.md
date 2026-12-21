# Plan: <plan-name>

<!--
STRUCTURAL TEMPLATE - DO NOT COPY-PASTE
Generate actual content for each section based on your specific plan.
Read `specs/mission.md` for project-specific commands.
-->

## Summary

One-paragraph description of what this plan achieves (max two sentences).

## Context

Required for new features and significant changes. Skip for small fixes. A bullet list of the problem and the forces behind this change, one fact per bullet. No decisions: a choice the user did not make is a direction in `intent.md`. Structural changes to the system (components, boundaries, data flow, interfaces, constraints, external dependencies) go in the architecture delta, `architecture.md` in the plan directory, not here. Point to the delta from a bullet.

- <fact about the problem or a force behind this change>
- <fact>

## Features

| Feature | Status | Spec |
|---------|--------|------|
| <feature-name> | NEW / CHANGED / REMOVED | `<path>/spec.md` |

Status values:
- **NEW**: Feature doesn't exist yet
- **CHANGED**: Modifying existing feature behavior
- **REMOVED**: Deprecating/deleting feature

## Impact

What changes for users, operators, or downstream systems once this ships. Call out breaking changes explicitly. Write "None" if there is no user-facing impact.

## Requirements

Optional: High-level requirements if not fully captured in feature specs

| Requirement | Details |
|-------------|---------|
| ... | ... |

## Dependencies

Optional: External dependencies, libraries, or prerequisite work

## Migration

Optional: For changes affecting existing data/structure

| Current | New |
|---------|-----|
| ... | ... |

## Dead Code Removal

Required: Identify obsolete code to remove

| Type | Location | Reason |
|------|----------|--------|
| Function | `<path>` | Replaced by X |
| Test | `<path>` | Tests removed feature |
| Module | `<path>` | No longer used |

## Adjacent Code

Required: decisions about existing code the change generalizes, refactors, or splits into a `refactor-` plan, or "None". Only decisions that change scope or design. Unrelated cleanups go under Follow-ups.

| Decision | Location | Reason |
|----------|----------|--------|
| Generalize / Refactor / Split | `<path>` | <the duplication removed, or the workaround avoided> |

Follow-ups: <unrelated cleanups found, or none>

## Verification

<!--
IMPORTANT: Generate actual commands from specs/mission.md § Commands.
Do NOT copy placeholders below. Replace with real values.
-->

### Scenario Coverage

<!-- Map every new or changed scenario to an integration test. -->

| Scenario | Test Type | Test Location | Test Name |
|----------|-----------|---------------|-----------|
| <scenario from spec> | Integration / Unit | `<test-file-path>` | `<test_function_name>` |

- **Integration test**: default for all scenarios
- **Unit test**: only for pure computation with no I/O or side effects
- A feature is complete when ALL its scenarios have passing tests

### Manual Testing

<!-- One entry per feature. Concrete commands against the built software. -->

| Feature | Command | Expected Output |
|---------|---------|-----------------|
| <feature from table above> | `<actual CLI command or action>` | <observable outcome> |

### Checklist

<!-- Read specs/mission.md § Commands. Fill with ACTUAL commands, no placeholders. -->

| Step | Command | Expected |
|------|---------|----------|
| Build | `<from mission.md>` | Exit 0 |
| Test | `<from mission.md>` | 0 failures |
| Lint | `<from mission.md>` | 0 errors/warnings |
| Format | `<from mission.md>` | No changes |
