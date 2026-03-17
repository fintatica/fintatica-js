# How to handle errors and retries

## Goal

Implement consistent error handling and safe retries for Fintatica API calls.

## Assumptions

- Your client throws errors with `status`, `code`, and optional `errorData`.
- You want deterministic behavior in production workloads.

## Steps

1. Classify retryable errors.

Retry only transient failures:

- `429` (`rate_limit_exceeded`)
- `5xx` server errors
- network timeouts

Do not retry validation/auth errors such as `invalid_request` and `invalid_api_key`.

2. Wrap calls with bounded exponential backoff.

```js
export async function withRetry(run, maxAttempts = 4) {
  let attempt = 0;

  while (attempt < maxAttempts) {
    try {
      return await run();
    } catch (err) {
      const retryable =
        err.code === 'rate_limit_exceeded' ||
        err.status >= 500 ||
        err.name === 'AbortError';

      attempt += 1;
      if (!retryable || attempt >= maxAttempts) throw err;

      const backoffMs = 200 * (2 ** (attempt - 1));
      await new Promise((resolve) => setTimeout(resolve, backoffMs));
    }
  }
}
```

3. Log structured error context.

```js
try {
  await withRetry(() => client.funds.list({ page_size: 100, page: 0 }));
} catch (err) {
  console.error({
    message: err.message,
    status: err.status,
    code: err.code,
    errorData: err.errorData
  });
}
```

4. Surface actionable messages to users.

Map API error codes to user-facing text, for example:

- `invalid_api_key` -> "Your API key is invalid or missing."
- `rate_limit_exceeded` -> "Rate limit reached. Please retry in a moment."

## Expected result

Your integration retries only when safe, and failures remain diagnosable through stable error codes.

Related reference: [Error codes](../reference/error-codes.md).
