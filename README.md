# fintatica-js

JavaScript and TypeScript SDK documentation for Fintatica APIs.

> Status: pre-release (last updated: 2026-03-17).
> The `@fintatica/sdk` package is not published yet. This repository currently documents the planned v1 interface and integration patterns.

## Who this is for

- External integrators using Node.js/TypeScript to consume Fintatica APIs.

## Documentation

- [Tutorials](./docs/tutorials/build-your-first-fintatica-call.md)
- [How-to guides](./docs/how-to/configure-client-auth-and-base-url.md)
- [Reference](./docs/reference/status-and-scope.md)
- [Explanation](./docs/explanation/why-sdk-mirrors-api.md)

## Current API contract focus

The SDK follows `apps/api` as the source of truth. Current high-priority endpoints:

- `GET /v1/health`
- `GET /v1/funds`
- `GET /v1/fund/:fundId`
- `GET /v1/fund/:fundId/portfolio`
- `GET /v1/fund/:fundId/portfolio-full`
- `GET /v1/ipca/flights`

See the [reference section](./docs/reference/client-interface-draft.md) for the draft method mapping.

## Stability notes

- The SDK is pre-release and may change before `v1.0.0`.
- API contract changes in `apps/api` may update this draft interface.
- Error `code` values are treated as stable integration identifiers.
