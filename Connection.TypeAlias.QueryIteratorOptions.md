[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / QueryIteratorOptions

# Type Alias: QueryIteratorOptions\<RT\>

```ts
type QueryIteratorOptions<RT> = QueryOptions<RT> & AsyncRowIteratorOptions<RT>;
```

Defined in: [Connection.ts:61](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/Connection.ts#L61)

Options for [Connection.queryIterator](../wiki/Connection.Class.Connection#queryiterator).

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)
