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

## Milestone 1

Milestone 1 establishes the smallest possible working interaction model.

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

### Lifecycle

1. A requester creates an Intent  
2. The approver exercises Approve  
3. The Intent is archived  
4. A Consent is created  

This models a real interaction without introducing unnecessary complexity.

---

## Example

A minimal demo flow is provided:

- allocate parties  
- create an Intent  
- approve it  
- verify the resulting Consent  

The example ensures that:

- authorization is correct  
- state transitions are explicit  
- interaction identity is preserved  

---

## Repository Structure

```text
daml/
  Canton/
    InteractionPrimitives/
      Primitives/
        Intent.daml
        Consent.daml
      Examples/
        IntentConsentDemo.daml

docs/
  architecture/
    milestone-1.md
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

- core primitives are written  
- lifecycle is defined and demonstrable  
- abstractions are intentionally minimal  

The focus is on establishing a solid foundation before expanding scope.

---

## Next Steps

Upcoming work will focus on extending the interaction lifecycle while preserving simplicity:

- explicit negative transitions (reject, cancel)  
- minimal resolution layer  
- validation of edge cases  
- additional example compositions  

Future milestones will be driven by real usage, not speculative design.

---

## Philosophy

This project does not try to make Canton easier by hiding its model.

It makes it easier by making interaction structure explicit.

The goal is to reduce friction not just in writing code, but in thinking in Canton.
