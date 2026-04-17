# Canton Interaction Primitives

A reusable interaction layer for multi-party application composition on Canton / Daml.

---

## Motivation

Canton provides strong primitives for authorization and visibility, but application-level interaction patterns are still reimplemented from scratch.

In practice, developers repeatedly rebuild the same workflows:

- request / response flows  
- approval logic  
- multi-party coordination  
- lifecycle transitions  

Each implementation differs slightly in structure, state handling, and edge-case behavior.

This leads to:

- duplicated effort  
- inconsistent patterns across projects  
- subtle lifecycle bugs  
- unnecessary cognitive overhead  

This project addresses that gap.

It introduces a minimal, reusable set of interaction primitives that make multi-party workflows explicit, consistent, and composable.

---

## Core Idea

Most Canton applications follow the same fundamental lifecycle:

Intent -> Consent -> Resolution

- Intent: a party expresses a request  
- Consent: one or more parties approve or reject  
- Resolution: the interaction reaches a terminal state  

Today, this lifecycle is implicit and repeatedly re-derived.

This project makes it explicit.

---

## Scope

This repository does not aim to be a framework.

It is intentionally:

- minimal  
- composable  
- application-layer focused  

It does not provide:

- UI tools  
- domain-specific logic  
- workflow engines  
- high-level abstractions  

Instead, it defines a small set of primitives that can be combined into real workflows.

---

## Milestones 1-2

The current implementation covers the first two milestones:
- Milestone 1: minimal intent/consent interaction core
- Milestone 2: negative transitions and minimal resolution outcomes

### Primitives

#### Intent

Represents a request initiated by one party and observed by another.

- created by requester  
- observed by approver  
- carries a stable interactionId  

#### Consent

Represents a successful approval of an interaction.

- created upon approval  
- signed by approver  
- observed by requester  

#### Rejection

Represents an explicit negative decision by the approver.

- created when approver rejects an intent  
- signed by approver  
- observed by requester  
- carries a rejection reason  

#### Cancellation

Represents an explicit cancellation by the requester.

- created when requester cancels an intent  
- signed by requester  
- observed by approver  
- carries a cancellation reason  

### Lifecycle (Current)

1. A requester creates an Intent  
2. The approver exercises Approve  
3. The Intent is archived  
4. A Consent is created  

Alternative terminal paths:
- Approver can exercise `Reject` to create `Rejection`
- Requester can exercise `Cancel` to create `Cancellation`

All three outcomes are modeled as explicit terminal ledger states.

---

## Examples

Two script demos are provided:

1. `IntentConsentDemo.demo` (happy path)
- allocate parties  
- create an Intent  
- approve it  
- verify the resulting Consent  

2. `IntentLifecycleValidationDemo.demo` (validation-focused)
- validates allowed transitions (`Approve`, `Reject`, `Cancel`)
- validates forbidden transitions with `submitMustFail`

These examples ensure that:

- authorization is correct  
- state transitions are explicit  
- interaction identity is preserved  
- negative paths are handled explicitly  

---

## Repository Structure

```text
daml/
  Canton/
    InteractionPrimitives/
      Primitives/
        Intent.daml
        Consent.daml
        Resolution.daml
      Examples/
        IntentConsentDemo.daml
        IntentLifecycleValidationDemo.daml

docs/
  architecture/
    milestone-1.md
    milestone-2.md
  development/
    design-notes.md

daml.yaml
```

- Primitives contains reusable ledger-level building blocks  
- Examples contains minimal composition  
- docs/architecture captures technical decisions  
- docs/development contains internal design context  

---

## Design Principles

The project is guided by three constraints:

- avoid overengineering  
- avoid premature abstraction  
- avoid over-opinionated design  

The goal is not completeness.

The goal is correctness and composability.

---

## Current Status

This is an early-stage implementation.

- milestone 1 interaction core is complete  
- milestone 2 negative paths and minimal resolution are complete  
- lifecycle transitions are defined and script-validated  

The focus is on establishing a solid foundation before expanding scope.

---

## Next Steps

Upcoming work will focus on milestone 3 while preserving simplicity:

- multi-party approval patterns (beyond single approver)
- threshold/sequential approval compositions
- additional reference interaction compositions

Future milestones will be driven by real usage, not speculative design.

---

## Philosophy

This project does not try to make Canton easier by hiding its model.

It makes it easier by making interaction structure explicit.

The goal is to reduce friction not just in writing code, but in thinking in Canton.
