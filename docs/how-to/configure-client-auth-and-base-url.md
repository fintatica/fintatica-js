# How to configure client auth and base URL

## Goal

Configure a reusable client with API key authentication and environment-specific base URLs.

## Assumptions

- You already have a Fintatica API key.
- You are integrating from Node.js or TypeScript.
- You want one client factory that works across local/dev/prod.

## Steps

1. Define environment variables.

```bash
export FINTATICA_API_KEY='your-api-key'
export FINTATICA_BASE_URL='https://api.fintatica.com.br'
export FINTATICA_TIMEOUT_MS='15000'
```

2. Build a client factory.

```js
export function loadClientConfig(env = process.env) {
  if (!env.FINTATICA_API_KEY) throw new Error('FINTATICA_API_KEY is required');

  return {
    apiKey: env.FINTATICA_API_KEY,
    baseUrl: env.FINTATICA_BASE_URL || 'https://api.fintatica.com.br',
    timeoutMs: Number(env.FINTATICA_TIMEOUT_MS || 15000)
  };
}
```

3. Initialize the client once and share it in your app.

```js
import { createClient } from './fintatica-preview-client.mjs';
import { loadClientConfig } from './config.mjs';

export const fintatica = createClient(loadClientConfig());
```

4. Verify with a health check.

```js
const res = await fintatica.health.check();
console.log(res.data.status); // ok
```

## Expected result

Your integration uses the same auth and base URL configuration in every runtime, with no hardcoded secrets.

Related reference: [Client interface (draft)](../reference/client-interface-draft.md).
