# Versioning and compatibility model

## Context

The SDK is pre-release and tracks an API that is still evolving. A clear compatibility policy is required so integrators can update with confidence.

## Core concept

The SDK and API are released independently, but compatibility is anchored to API contract changes.

Proposed model:

- SDK uses semantic versioning.
- API-breaking changes trigger major SDK releases.
- Additive API changes are reflected in minor SDK releases.
- Internal fixes and docs corrections use patch releases.

## Alternatives and trade-offs

Alternative: publish SDK versions on every API change, including non-contract changes.

Why not use it as default:

- Creates release noise
- Increases upgrade fatigue for integrators
- Reduces signal in changelogs

Chosen approach: release SDK only when contract-visible behavior or SDK ergonomics change.

## Higher-level perspective

A compatibility model is a trust mechanism. Stable, explicit versioning lets external teams adopt the SDK in production without fearing silent contract drift.

Related reference: [Status and scope](../reference/status-and-scope.md).
