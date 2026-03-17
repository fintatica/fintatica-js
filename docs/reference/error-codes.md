# Error codes

Error codes are returned by API responses and should be preserved by the SDK.

## Error payload format

| Field | Type | Description |
| --- | --- | --- |
| `success` | `boolean` | Always `false` for errors |
| `message` | `string` | Human-readable message |
| `code` | `string` | Stable machine-readable code |
| `error_data` | `object \| null` | Additional structured details |

## Known codes

| Code | Typical HTTP status | Meaning | Retry recommended |
| --- | --- | --- | --- |
| `invalid_api_key` | `401` | API key missing or invalid | no |
| `rate_limit_exceeded` | `429` | Per-key request limit reached | yes |
| `route_not_found` | `404` | Endpoint does not exist | no |
| `invalid_request` | `400` | Parameters failed validation | no |
| `no_records_found` | `404` | Query is valid but has no records | no |
| `fund_not_found` | `404` | Fund identifier does not exist | no |
| `portfolio_not_found` | `404` | No portfolio data for requested fund/date | no |
| `error` | varies | Generic server/application error | case-by-case |

## SDK error shape (draft)

| Field | Type | Description |
| --- | --- | --- |
| `message` | `string` | Error message from API or transport layer |
| `status` | `number` | HTTP status code |
| `code` | `string` | API error code (or `unknown_error`) |
| `errorData` | `object \| null` | Forwarded `error_data` payload |

Related guide: [How to handle errors and retries](../how-to/handle-errors-and-retries.md).
