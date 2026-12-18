[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / QueryIteratorOptions

# Type Alias: QueryIteratorOptions\<RT\>

```ts
type QueryIteratorOptions<RT> = QueryOptions<RT> & AsyncRowIteratorOptions<RT>;
```

Defined in: [Connection.ts:64](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L64)

Options for [Connection.queryIterator](../wiki/Connection.Class.Connection#queryiterator).

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)
