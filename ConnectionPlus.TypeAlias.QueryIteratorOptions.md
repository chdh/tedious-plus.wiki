[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / QueryIteratorOptions

# Type Alias: QueryIteratorOptions\<RT\>

```ts
type QueryIteratorOptions<RT> = QueryOptions<RT> & AsyncRowIteratorOptions<RT>;
```

Defined in: [ConnectionPlus.ts:59](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L59)

Options for [ConnectionPlus.queryIterator](../wiki/ConnectionPlus.Class.ConnectionPlus#queryiterator).

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/TediousUtils.TypeAlias.RowType)
