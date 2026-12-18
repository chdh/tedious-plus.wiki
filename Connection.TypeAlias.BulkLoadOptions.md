[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / BulkLoadOptions

# Type Alias: BulkLoadOptions

```ts
type BulkLoadOptions = Tedious_BulkLoadOptions & BasicRequestOptions;
```

Defined in: [Connection.ts:72](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L72)

Options for [Connection.bulkLoad](../wiki/Connection.Class.Connection#bulkload).

In addition to `timeoutMs`, the Tedious bulk load options can be specified
(`checkConstraints`, `fireTriggers`, `keepNulls`, `lockTable`, `order`).
