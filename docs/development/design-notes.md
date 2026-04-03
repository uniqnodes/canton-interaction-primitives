# Design Notes

## Project
- Name: `canton-interaction-primitives`
- Purpose: reusable interaction primitives for multi-party Canton/Daml applications.
- Positioning: application-layer composition kit, not a framework or workflow engine.

## Product Direction
- Core lifecycle model: `Intent -> Consent -> Resolution`.
- Milestone 1 scope: implement only `Intent` and `Consent` with a minimal working flow.

## Current Milestone Status
- Implemented primitives:
  - `Intent` template (request initiation, pending state as an active contract)
  - `Consent` template (approval artifact created by approver)
- Implemented transition:
  - `Intent.Approve` (controller: approver) archives `Intent` and creates `Consent`.
- Implemented example:
  - `IntentConsentDemo.demo` script: requester creates an intent, approver approves it.

## Explicit Non-Goals For Milestone 1
- No threshold or multi-stage approvals.
- No expiration/timeout semantics.
- No execution primitive.
- No workflow builder or domain adapters.
- No code generation or CLI scaffolding.

## Design Constraints
- Keep primitives small and composable.
- Favor explicit contract transitions over abstraction layers.
- Avoid speculative generalization until concrete use-cases require it.
- Preserve sober naming and structure for long-term maintainability.

## Repository Conventions
- Daml sources live under `daml/Canton/InteractionPrimitives/...`.
- Architecture notes live under `docs/architecture/`.
- Public project framing lives in `README.md`.
- Keep comments concise and technical.

## Next Milestone Direction (Tentative)
- Add a minimal `Resolution` primitive and close-out semantics.
- Add cancellation and rejection as explicit transitions.
- Add small test matrix for permitted and forbidden transitions.
