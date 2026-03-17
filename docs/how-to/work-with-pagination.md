# How to work with pagination

## Goal

Fetch complete datasets safely from paginated endpoints.

## Assumptions

- You already have a configured client.
- You understand basic async/await usage.

## Steps

1. Pick a page size that balances throughput and response size.

Use `page_size` between `1` and `1000`.

2. Start from page `0` and iterate.

```js
export async function* listAllFunds(client, baseParams = {}, pageSize = 100) {
  let page = 0;

  while (true) {
    try {
      const res = await client.funds.list({ ...baseParams, page_size: pageSize, page });
      const rows = res.data || [];

      if (rows.length === 0) return;
      yield rows;

      if (rows.length < pageSize) return;
      page += 1;
    } catch (err) {
      if (err.code === 'no_records_found') return;
      throw err;
    }
  }
}
```

3. Consume pages incrementally.

```js
let count = 0;
for await (const pageRows of listAllFunds(client, { status: 'FUNCIONAMENTO_NORMAL' }, 200)) {
  count += pageRows.length;
}
console.log('Total rows processed:', count);
```

4. Add checkpointing for long jobs.

Persist the last successful page index so you can resume without reprocessing all records.

## Expected result

You can stream large result sets without loading all rows into memory and without failing on final-page `404` responses.

Related reference: [Error codes](../reference/error-codes.md).
