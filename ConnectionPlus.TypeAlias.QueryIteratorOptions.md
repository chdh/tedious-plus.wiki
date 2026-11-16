[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / QueryIteratorOptions

# Type Alias: QueryIteratorOptions\<RT\>

```ts
type QueryIteratorOptions<RT> = QueryOptions<RT> & AsyncRowIteratorOptions<RT>;
```

Defined in: [ConnectionPlus.ts:60](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L60)

Options for [ConnectionPlus.queryIterator](../wiki/ConnectionPlus.Class.ConnectionPlus#queryiterator).

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)
