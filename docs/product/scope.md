# Capability scope and boundaries

## Scope statement

GeospatialTwinMesh documents reusable geospatial and spatial-temporal primitives for coordinate systems, geocoding, raster/vector layers, routing, geofencing, asset location, spatial joins, and time-aware digital-twin snapshots.

The scope below describes capability areas and boundaries to validate. It is not an architecture or implementation decision.

## Included capability areas

### Spatial reference and location

- Represent coordinate-system and spatial-reference context.
- Support geocoding and location references where relevant data is available.
- Preserve the context needed to interpret coordinates consistently.
- Make uncertainty or ambiguity in geographic references visible.

### Spatial data layers

- Describe raster and vector layer concepts and relevant metadata.
- Support spatial relationships and joins between geographic features.
- Relate domain assets to geographic locations without owning their domain lifecycle.
- Make coverage, resolution, freshness, and data limitations explicit where applicable.

### Routing and geofencing

- Provide reusable routing-related spatial primitives.
- Represent geographic boundaries and geofence relationships.
- Surface assumptions and limitations that affect route or boundary calculations.
- Leave domain-specific optimization objectives and operational actions to consumers.

### Spatial-temporal and digital-twin context

- Represent spatial state with relevant time context.
- Support snapshots that allow consumers to reason about how asset or geographic state changes.
- Distinguish observed state from inferred or simulated state.
- Leave domain simulation, prediction, and operational decisions to consuming products.

## Explicit exclusions and boundaries

- **Complete 3D visualization:** the capability is not defined as a 3D rendering or visualization platform.
- **Full simulation environment:** time-aware snapshots do not imply a complete digital-twin simulation engine.
- **Domain risk models:** consumers own domain-specific risk scoring, prediction, and decision models.
- **Operational decisions:** consumers own business rules, policies, and actions based on spatial outputs.
- **Geospatial database replacement:** no decision to replace an existing spatial database or geospatial engine is made.
- **Provider commitment:** no geocoding, map, routing, raster, or vector data provider is selected.
- **Distribution commitment:** package, SDK, service, or other distribution form remains unresolved.

## Quality and interoperability concerns to validate

- Coordinate reference and transformation correctness.
- Geocoding ambiguity and location precision.
- Raster/vector format and metadata interoperability.
- Spatial-join semantics and boundary conditions.
- Routing coverage, freshness, and constraint handling.
- Geofence edge cases and temporal validity.
- Snapshot consistency and time interpretation.
- Dependency, compatibility, and deprecation expectations for consumers.

These are validation concerns, not claims that a particular control or implementation has been completed.

## Open ownership and distribution questions

The canonical maintainer, actual consuming repositories, stable versioned contract, supported runtimes, dependency policy, compatibility guarantees, conformance fixtures, and smallest suitable distribution form remain unresolved. They should be validated with concrete consumers before being recorded as decisions.
