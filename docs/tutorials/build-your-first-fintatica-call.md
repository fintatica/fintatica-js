# Build your first Fintatica call

## Goal

Create a small Node.js script that calls Fintatica endpoints using the same client shape planned for `@fintatica/sdk`.

## Prerequisites

- Node.js 20+
- A Fintatica API key
- Network access to the API host (`https://api.fintatica.com.br` by default)

## Step 1: Create a project folder

```bash
mkdir fintatica-js-quickstart
cd fintatica-js-quickstart
npm init -y
npm pkg set type=module
```

Expected result: a `package.json` exists with `"type": "module"`.

## Step 2: Create a preview client module

Create `fintatica-preview-client.mjs`:

```js
export function createClient({ apiKey, baseUrl = 'https://api.fintatica.com.br', timeoutMs = 15000 }) {
  if (!apiKey) throw new Error('apiKey is required');

  async function request(path, query = {}) {
    const url = new URL(path, baseUrl);
    Object.entries(query).forEach(([key, value]) => {
      if (value !== undefined && value !== null) url.searchParams.set(key, String(value));
    });

    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

    const response = await fetch(url, {
      method: 'GET',
      headers: { 'x-api-key': apiKey },
      signal: controller.signal
    });

    clearTimeout(timeoutId);

    const payload = await response.json();
    if (!response.ok || payload.success === false) {
      const err = new Error(payload.message || 'Request failed');
      err.status = response.status;
      err.code = payload.code || 'unknown_error';
      err.errorData = payload.error_data || null;
      throw err;
    }

    return payload;
  }

  return {
    health: {
      check: () => request('/v1/health')
    },
    funds: {
      list: (params = {}) => request('/v1/funds', params)
    }
  };
}
```

Expected result: a reusable `createClient` function that exposes `health.check()` and `funds.list()`.

## Step 3: Create your first call script

Create `index.mjs`:

```js
import { createClient } from './fintatica-preview-client.mjs';

const client = createClient({
  apiKey: process.env.FINTATICA_API_KEY,
  baseUrl: process.env.FINTATICA_BASE_URL || 'https://api.fintatica.com.br'
});

const health = await client.health.check();
console.log('Health:', health.data.status, health.data.timestamp);

const funds = await client.funds.list({ page_size: 1, page: 0 });
console.log('Funds returned:', funds.data.length);
console.log('First fund id:', funds.data[0]?.id || 'none');
```

Expected result: script file ready to call two endpoints.

## Step 4: Run the script

```bash
FINTATICA_API_KEY='your-api-key' node index.mjs
```

Expected result: terminal output with `Health: ok` and at least one fund entry when data exists.

## Final result

You now have a working integration pattern that matches the planned SDK shape. When `@fintatica/sdk` is published, replace your local preview module with the package import.

Next: [How to configure client auth and base URL](../how-to/configure-client-auth-and-base-url.md) and [Client interface (draft)](../reference/client-interface-draft.md).
