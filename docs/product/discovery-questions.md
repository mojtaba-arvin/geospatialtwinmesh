# Discovery questions

These questions identify evidence needed to validate the GeospatialTwinMesh shared-capability concept. They are intentionally open and do not prescribe an architecture or distribution form.

## Ownership and consumers

1. Who is the accountable maintainer for the shared capability?
2. Which concrete products or repositories need these spatial primitives today?
3. Which consumers have explicitly confirmed that they would adopt a shared contract?
4. Which spatial workflows are genuinely common across those consumers?
5. What maintenance commitment can the canonical owner make?

## Spatial reference and geocoding

6. Which coordinate systems and reference transformations must be understood by the initial consumers?
7. How should coordinate precision, ambiguity, and invalid locations be represented?
8. Which geocoding workflows are needed, and what data sources are permitted?
9. How should geographic coverage and source freshness be communicated?

## Spatial layers and relationships

10. Which raster and vector data representations are required by actual consumers?
11. What metadata is needed to interpret spatial layers consistently?
12. Which spatial joins or relationship types are common across consumers?
13. How should boundary conditions and geometries that overlap or touch be interpreted?
14. What asset-location information is reusable without owning the asset's domain lifecycle?

## Routing and geofencing

15. Which route-related calculations are shared, and which depend on domain-specific objectives?
16. What network, cost, or constraint information is needed to interpret a route?
17. Which geofence shapes and membership conditions are required?
18. How should temporal validity and geofence boundary cases be represented?

## Spatial-temporal snapshots

19. What does a time-aware snapshot need to preserve for consumers?
20. How should observed, inferred, and simulated states be distinguished?
21. What time precision, validity interval, and freshness semantics are required?
22. Which digital-twin workflows need spatial snapshots without requiring a complete simulation environment?

## Contracts, conformance, and compatibility

23. What stable versioned contract is shared by the confirmed consumers?
24. Which supported runtimes and compatibility expectations are required?
25. What dependency and deprecation policies are acceptable?
26. Which representative fixtures can become consumer-facing conformance tests?
27. How should malformed, missing, unauthorized, or stale inputs fail explicitly?

## Distribution and adoption

28. Is a package, SDK, adapter, service, or another distribution form the smallest suitable option?
29. What evidence would justify a separately deployed service rather than a library or contract?
30. How will consumer maintainers confirm adoption and report breaking-change impact?
31. What operational ownership and support expectations apply?

## Evidence needed before stronger claims

Before documenting a stable shared contract or adoption claim, obtain:
- Explicit maintainer and consumer confirmation.
- Representative consumer workflows and fixtures.
- A repeatable conformance test suite.
- A documented compatibility and deprecation policy.
- Evidence that the chosen distribution form is the smallest suitable one.

Until then, consumer fit, stable contracts, and distribution remain unresolved.
