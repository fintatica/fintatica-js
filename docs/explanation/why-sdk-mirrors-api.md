# Why the SDK mirrors the API

## Context

Fintatica is a multi-repository system where the API (`apps/api`) is the contract source of truth. The frontend and SDKs are downstream consumers.

## Core concept

The JavaScript SDK is intentionally thin: it maps API endpoints to idiomatic JS methods without redefining business semantics. This keeps behavior predictable and reduces divergence between direct API usage and SDK usage.

The design principle is:

- API owns route semantics, validation, auth behavior, and error codes.
- SDK owns developer ergonomics, typed interfaces, retries, and pagination helpers.

## Trade-offs

Benefits:

- Faster alignment when API contracts change
- Lower risk of hidden behavior differences
- Easier cross-language parity with Python and R SDKs

Costs:

- SDK cannot freely invent abstractions that obscure API behavior
- Some endpoint details remain visible to callers
- Breaking API changes still require coordinated SDK updates

## Higher-level perspective

This model prioritizes reliability over abstraction depth for v1. Once contract publication and release workflows stabilize, the SDK can safely add higher-level helpers while preserving transparent mapping to the underlying API.
