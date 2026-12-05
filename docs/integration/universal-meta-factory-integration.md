# Universal-X and Universal Meta Factory Integration

## Decision
Universal-X is the federation and interoperability layer. UMF remains the authority for universal needs, world-model portfolio, factory ontology/registry, factory creation, composition, lifecycle and evolution.

| Concern | System of record | Universal-X role |
|---|---|---|
| Universal needs taxonomy | UMF: docs/universal-needs-taxonomy.md | Reference IDs and map outcomes |
| World-model domains/catalog | UMF: docs/factory-catalog.md | Federate model references |
| Factory ontology/registry/composition | UMF | Reference manifests, versions and capabilities |
| Factory schema/lifecycle implementation patterns | EMF | Reuse contracts and validation semantics |
| Domain ontologies and products | Domain repositories | Map and reference, never overwrite |
| Cross-ecosystem identifiers/mappings/contracts | Universal-X | Own and version |
| Federation conformance profiles | Universal-X | Define profiles; evidence supplied by owners/assessors |

## Reuse these existing assets
UMF: universal-needs taxonomy, world-model/factory catalog, reference architecture, human capability model, global framework/initiative/indicator/world-model registries.
EMF: factory meta-model, factory ontology, V2.2 factory ontology and registry design, factory/capability/dependency schemas, registry, validator and lifecycle CLI.

Repositories:
- https://github.com/rvijayagopalan-dev/universal-meta-factory
- https://github.com/rvijayagopalan-dev/enterprise-meta-factory

## Federation envelope
Each source reference records authorityRef, sourceVersion, retrievedAt, optional validUntil, mappingRefs, syncMode (reference-only, event-fed, scheduled snapshot) and freshnessStatus (current, stale, unavailable, disputed). Conflicts require review; missing source records remain unresolved.

## Integration patterns
1. Reference-only by default.
2. Manifest adapter with signed/versioned manifest and provenance.
3. Event-fed lifecycle/version updates with event ID and ordering metadata.
4. Snapshot projection only as a cache with source version, hash, retrieval time and expiry.

## Example
UMF owns factory.research. Universal-X references its URI and maps published capabilities to outcomes. A research ecosystem lists it as a participant. Factory implementation and lifecycle remain with UMF/domain owner.

## Prohibited duplication
No second factory authoring lifecycle, factory composition engine, universal-needs registry or copied implementation repositories. The Universal-X explorer is a read-only projection, not an authoritative runtime registry.

## Backlog
UMF needs/world-model adapter; UMF/EMF factory manifest adapter; ID/URI alignment ADR; cross-repository contract tests; drift/freshness dashboard; conflict review workflow.
