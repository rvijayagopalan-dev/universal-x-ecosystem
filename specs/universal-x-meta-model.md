# Universal-X Canonical Meta-Model Specification

**Version:** 1.0.0-draft · **Status:** Draft for implementation  
**Author:** @rvijayagopalan Vijayagopalan Raveendran

## Scope

Defines canonical concepts and minimum metadata for registering and connecting Universal-X components. Domain extensions may add fields but must not redefine core semantics.

## Core entity types

| Type | Meaning | Required semantic fields |
|---|---|---|
| Need | Desired condition or problem | Statement, beneficiaries, priority |
| Domain | Bounded field of activity | Name, scope, steward |
| Ecosystem | Actors and resources interacting under rules | Participants, boundaries, governance |
| Actor | Human, organization or autonomous service | Identity, role, authority |
| Capability | Ability to produce an outcome | Outcome, inputs, dependencies |
| Asset | Resource with identity and lifecycle | Owner, type, state, provenance |
| Factory | Repeatable transformation system | Inputs, process, outputs, controls |
| OperatingSystem | Domain runtime and coordination layer | Runtime, state, policies, interfaces |
| Network | Connected nodes and relationships | Topology, protocols, trust model |
| Platform | Reusable capability surface | Services, interfaces, consumers |
| Product | Versioned deliverable or offering | Specification, lifecycle, owner |
| Service | Delivered activity or outcome | Contract, provider, consumer |
| Agent | Autonomous or semi-autonomous actor | Identity, goals, tools, permissions |
| Ontology | Formal conceptual model | Terms, relations, constraints, version |
| WorldModel | Representation of entities and dynamics | Scope, state, evidence, update policy |
| Outcome | Observable change | Metric, baseline, target, evidence |
| Value | Benefits and costs for stakeholders | Beneficiaries, measures, time horizon |

## Universal component envelope

Illustrative JSON instance:

~~~json
{
  "id": "urn:universal-x:factory:example:product-factory",
  "type": "Factory",
  "name": "Universal Product Factory",
  "description": "Reusable product creation and lifecycle capability",
  "version": "1.0.0",
  "lifecycleState": "proposed",
  "domain": ["digital", "commerce"],
  "owner": "urn:universal-x:actor:organization:example",
  "stewards": [],
  "interfaces": [],
  "inputs": [],
  "outputs": [],
  "dependencies": [],
  "policies": [],
  "dataClassification": "internal",
  "provenance": [],
  "evaluations": []
}
~~~

Implementations must populate real identifiers, owners, evidence and timestamps.

## Lifecycle states

proposed → designed → validated → active → deprecated → retired.

Transitions must be authorized, audited and versioned. Domain-specific states require explicit mappings.

## Relationship vocabulary

- addresses: Need → Capability / Solution
- belongsTo: Component → Domain / Ecosystem
- participatesIn: Actor → Ecosystem
- owns: Actor → Asset / Component
- provides: Factory / Platform → Capability / Service
- consumes: Factory / Agent → Capability / Service
- dependsOn: Component → Component
- composes: Factory / Platform → Component
- governedBy: Component → Policy
- securedBy: Component → TrustControl
- realizes: Output / Intervention → Outcome
- measuredBy: Outcome → Metric
- derivedFrom: Knowledge / Model → Evidence / Source
- interoperatesWith: Component ↔ Component

## Contract requirements

A factory contract declares purpose, accountable owner, input and output schemas, validation and quality criteria, dependencies, permissions, policy constraints, idempotency, retry and compensation behavior, observability, evaluation hooks, version compatibility and deprecation policy.

An OS contract additionally declares runtime boundaries, state ownership, scheduling and orchestration, policy enforcement points and recovery behavior.

A network contract additionally declares node identity, discovery, transport, trust boundaries, protocol negotiation and failure handling.

## Governance requirements

- No implicit cross-domain data access.
- No agent privilege escalation through composition.
- Delegated permissions are attributable and revocable.
- Consequential actions use risk-based human approval.
- Outputs informing consequential decisions carry provenance and uncertainty.
- Policy exceptions are time-bounded and auditable.
- Lifecycle transitions and schema migrations are reversible where feasible.

## Proposed conformance levels

| Level | Requirement |
|---|---|
| L0 — Described | Valid registry record |
| L1 — Contracted | Interfaces, schemas and dependencies declared |
| L2 — Governed | Identity, policy, ownership and audit implemented |
| L3 — Interoperable | Semantic and protocol compatibility tests pass |
| L4 — Observable | SLOs, traces, evaluation and provenance available |
| L5 — Adaptive | Governed learning and evolution demonstrated |

These are proposed maturity levels, not an external certification standard.

## Open decisions

Identifier namespace; JSON Schema versus JSON-LD; event envelope and correlation IDs; ontology import and mapping rules; policy decision and enforcement interfaces; conformance test format and certification authority.
