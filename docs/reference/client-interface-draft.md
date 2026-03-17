# Client interface (draft)

This page documents the planned public interface for `@fintatica/sdk`.

## `createClient(options)`

Returns a configured client for calling Fintatica APIs.

### Options

| Name | Type | Default | Description | Example |
| --- | --- | --- | --- | --- |
| `apiKey` | `string` | none | API key sent as `x-api-key` | `'abc123'` |
| `baseUrl` | `string` | `'https://api.fintatica.com.br'` | Base URL for all requests | `'http://localhost:1111'` |
| `timeoutMs` | `number` | `15000` | Request timeout in milliseconds | `10000` |
| `maxRetries` | `number` | `0` | Retry attempts for retryable errors | `2` |

### Minimal example

```js
import { createClient } from '@fintatica/sdk';

const client = createClient({
  apiKey: process.env.FINTATICA_API_KEY,
  baseUrl: process.env.FINTATICA_BASE_URL,
  timeoutMs: 15000,
  maxRetries: 2
});
```

## Methods

### `client.health.check()`

- HTTP: `GET /v1/health`
- Input: none
- Output: `{ success: true, data: { status: 'ok', timestamp: string } }`

### `client.funds.list(params)`

- HTTP: `GET /v1/funds`
- Input fields:
  - `page_size?: number (1..1000)`
  - `page?: number (>=0)`
  - `type?: string`
  - `status?: string`
- Output: `{ success: true, data: Fund[] }`

### `client.funds.get({ fundId })`

- HTTP: `GET /v1/fund/:fundId`
- Input fields:
  - `fundId: string | number`
- Output: `{ success: true, data: FundLookup[] }`

### `client.funds.getPortfolio({ fundId, date? })`

- HTTP: `GET /v1/fund/:fundId/portfolio`
- Input fields:
  - `fundId: string | number`
  - `date?: string` (API date selector)
- Output: portfolio summary and items for the selected fund/date

### `client.funds.getPortfolioFull({ fundId, date? })`

- HTTP: `GET /v1/fund/:fundId/portfolio-full`
- Input fields:
  - `fundId: string | number`
  - `date?: string` (API date selector)
- Output: expanded and categorized portfolio view

### `client.ipca.flights.list(params)`

- HTTP: `GET /v1/ipca/flights`
- Input fields:
  - `departure?: string` (`YYYY-MM-DD`)
  - `company?: 'azul' | 'gol' | 'latam'`
  - `source?: 'azul' | 'gol' | 'latam' | 'google'`
  - `departure_airport?: string`
  - `arrival_airport?: string`
  - `page_size?: number (1..1000)`
  - `page?: number (>=0)`
  - `sort_by?: 'departure' | 'company' | 'collected_date'`
  - `sort_order?: 'asc' | 'desc'`
  - `format?: 'json' | 'csv'`
  - `download?: boolean`
- Output:
  - JSON mode: `{ success: true, page, page_size, total_records, data: Flight[] }`
  - CSV mode: string/stream payload

Related guide: [How to work with pagination](../how-to/work-with-pagination.md).
