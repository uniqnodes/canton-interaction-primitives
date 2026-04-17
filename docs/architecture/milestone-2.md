# Milestone 2 Architecture Note

## Objective

Extend the milestone-1 interaction core with:
- explicit negative transitions (`Reject`, `Cancel`)
- minimal resolution semantics for non-success paths
- script-based validation of allowed and forbidden transitions

Milestone 2 keeps the same design constraints: minimal, explicit, composable.

## Model Extension

The interaction model now explicitly separates positive (approval) and negative (rejection, cancellation) outcomes, ensuring a complete and symmetric lifecycle representation.

### Intent Transition Surface

`Intent` now supports three consuming choices:
- `Approve` (controller: `approver`) -> creates `Consent`
- `Reject` (controller: `approver`) -> creates `Rejection`
- `Cancel` (controller: `requester`) -> creates `Cancellation`

Because choices are consuming, successful execution archives the original `Intent`.

All interaction paths (approval, rejection, cancellation) are terminal with respect to the original `Intent`, ensuring that no ambiguous or partially-resolved states remain on the ledger.

### Resolution Outcomes

Two outcome contracts are introduced under `Primitives.Resolution`:
- `Rejection`
  - signatory: `approver`
  - observer: `requester`
  - carries `reason : Text`
- `Cancellation`
  - signatory: `requester`
  - observer: `approver`
  - carries `reason : Text`

This keeps outcomes explicit and queryable without introducing orchestration layers.

## Validation Strategy

`IntentLifecycleValidationDemo.demo` validates:

Allowed paths:
- requester creates `Intent`
- approver executes `Approve`
- approver executes `Reject` with reason
- requester executes `Cancel` with reason

Forbidden paths:
- requester cannot execute `Approve`
- requester cannot execute `Reject`
- approver cannot execute `Cancel`

Forbidden paths are validated via `submitMustFail`.

This ensures that authorization constraints are enforced at the ledger level, not just by convention.

## Why This Shape

- Adds lifecycle completeness for common non-success paths.
- Preserves milestone-1 composability and clarity.
- Avoids premature workflow engines while still modeling real-world control boundaries.
- Ensures that all terminal outcomes are explicitly represented as ledger state.

## Deferred Decisions

- Expiration/timeout semantics as first-class primitives.
- Execution primitive and post-consent effect modeling.
- Threshold/sequential multi-approver policies (milestone 3 scope).
