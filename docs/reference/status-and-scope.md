# Status and scope

## Package status

- Name: `@fintatica/sdk` (planned)
- Publication status: not published yet
- Last reviewed: 2026-03-17
- Source of truth for contract: `apps/api`

## Scope for v1

- Typed JS/TS client for core Fintatica endpoints
- API key auth helpers
- Pagination helpers
- Consistent error mapping from API `code` values

## Out of scope for initial release

- Non-JavaScript language clients (owned by other repos)
- Streaming abstractions beyond standard HTTP requests
- Independent contract definition outside API repo

## Endpoint-to-method mapping (draft)

| API endpoint | SDK method (draft) | Auth required |
| --- | --- | --- |
| `GET /v1/health` | `client.health.check()` | no |
| `GET /v1/funds` | `client.funds.list(params)` | yes |
| `GET /v1/fund/:fundId` | `client.funds.get({ fundId })` | yes |
| `GET /v1/fund/:fundId/portfolio` | `client.funds.getPortfolio({ fundId, date? })` | yes |
| `GET /v1/fund/:fundId/portfolio-full` | `client.funds.getPortfolioFull({ fundId, date? })` | yes |
| `GET /v1/ipca/flights` | `client.ipca.flights.list(params)` | yes |

## Compatibility policy (draft)

- SDK follows semantic versioning.
- Breaking API contract changes require a major SDK release.
- Additive API fields may ship in minor releases.
- Patch releases are reserved for bug fixes and non-breaking docs corrections.

Related explanation: [Versioning and compatibility model](../explanation/versioning-and-compatibility.md).
