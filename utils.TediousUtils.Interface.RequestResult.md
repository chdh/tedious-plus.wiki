[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / RequestResult

# Interface: RequestResult\<RT\>

Defined in: [utils/TediousUtils.ts:15](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L15)

The result from executing an SQL request.

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

## Properties

### metadata

```ts
metadata: Tedious_ArrayRowMetadata;
```

Defined in: [utils/TediousUtils.ts:31](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L31)

Row metadata of the result set.

***

### rowCount

```ts
rowCount: number;
```

Defined in: [utils/TediousUtils.ts:20](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L20)

The number of rows affected or returned.

***

### rows

```ts
rows: Row<RT>[];
```

Defined in: [utils/TediousUtils.ts:26](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L26)

The rows returned by the query.
Only the first result set is processed. Extra result sets are ignored.
