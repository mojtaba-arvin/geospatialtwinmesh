# Capability overview

## Summary

GeospatialTwinMesh describes a reusable geospatial and spatial-temporal capability concept. It covers common primitives for coordinate systems, geocoding, raster and vector layers, routing, geofencing, asset location, spatial joins, and time-aware digital-twin snapshots.

The intent is to provide shared spatial foundations that can be useful across multiple domain products. A consuming product remains responsible for its own domain entities, risk models, policies, and operational decisions.

## Problem context

Products that work with locations and spatial data often need to handle similar concerns:
- Interpreting coordinates and coordinate reference systems consistently.
- Resolving addresses and place references into geographic locations.
- Working with raster and vector data layers.
- Relating assets and observations by spatial proximity or containment.
- Evaluating routes and geofence relationships.
- Understanding how asset or spatial state changes over time.

When each consumer handles these concerns independently, concepts and data-quality assumptions may diverge. A shared capability could reduce duplicated spatial reasoning, provided its contracts and boundaries are stable and genuinely useful to multiple consumers.

## Capability concept

GeospatialTwinMesh is intended to document reusable spatial and spatial-temporal primitives. It is not intended to own domain-specific risk scoring, business rules, or operational decisions.

Potential consumers may use these primitives to represent and analyze asset locations, spatial relationships, routes, geofences, and time-aware snapshots. The actual consumer set and the most valuable shared contract remain to be validated.

## Capability areas

- **Coordinate systems:** describe coordinate reference context and spatial interpretation.
- **Geocoding:** relate geographic locations to address or place references where appropriate.
- **Raster and vector layers:** work with common spatial data representations and their metadata.
- **Spatial joins:** relate features or assets based on spatial relationships.
- **Asset location:** represent and query the location context of domain assets.
- **Routing:** support route-related spatial calculations and comparisons.
- **Geofencing:** represent geographic boundaries and determine spatial membership or crossings.
- **Spatial-temporal snapshots:** describe spatial state at a point or interval in time for digital-twin use cases.

These are conceptual capability areas. They do not specify a storage engine, geospatial provider, runtime, API, data model, deployment, or implementation.

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Product teams building location-aware applications.
- Asset-management and monitoring products that need spatial context.
- Digital-twin products that need time-aware asset locations.
- Data and analytics teams working with spatial datasets.
- Engineering teams that need reusable geospatial primitives.

Concrete consumers and maintainer commitments remain open questions.

## Expected value to validate

Potential value includes consistent spatial interpretation, reduced duplication across consumers, and more reusable geospatial workflows. These outcomes must be validated with actual consumer evidence and representative conformance cases; no adoption or performance claim is made.

## Capability boundary

GeospatialTwinMesh is not a complete 3D renderer, simulation environment, or domain decision engine. Consumers retain ownership of their domain-specific models, policies, and operational actions.

See [Capability scope and boundaries](scope.md).
