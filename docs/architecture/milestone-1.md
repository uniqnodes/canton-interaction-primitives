# Milestone 1 Architecture Note

## Objective

Establish the smallest credible interaction core for Canton/Daml:
- `Intent`: initiation of a request by one party toward another.
- `Consent`: explicit approval by the designated approver.

## Model

### Intent Primitive

`Intent` is represented as an active contract with:
- `interactionId`: external or application-level correlation id
- `requester`: initiating party
- `approver`: designated consent party
- `request`: opaque request payload (`Text` for now)

Signatories/observers:
- signatory: `requester`
- observer: `approver`

### Consent Primitive

`Consent` is represented as a separate contract created on approval with:
- `interactionId`
- `requester`
- `approver`
- `request`

Signatories/observers:
- signatory: `approver`
- observer: `requester`

### Transition

`Intent.Approve`:
- controller: `approver`
- effects:
  1. archive `Intent`
  2. create `Consent`

This keeps the lifecycle explicit on-ledger and avoids hidden mutable state.

## Why This Shape

- Keeps milestone 1 minimal and real.
- Demonstrates a concrete multi-party transition.
- Leaves room for later `Resolution` modeling without forcing early abstractions.

## Deferred Decisions

- Rejection/cancellation/expiration semantics.
- Rich request payload typing beyond `Text`.
- Whether to model unified status contracts vs state-specific contracts for later phases.

## Verification

Milestone 1 has been verified locally with Daml 2.10.4.

The current primitives compile successfully, and the reference demo flow executes successfully on the IDE Ledger. This confirms that the milestone-1 interaction model is functioning as intended:

- an `Intent` can be created by the requester  
- the approver can exercise `Approve`  
- the original `Intent` is archived  
- a `Consent` contract is created  
- the interaction identity is preserved across the transition  

This verification is intentionally scoped to the current milestone.

Testing against a participant-backed ledger is planned for a later stage.