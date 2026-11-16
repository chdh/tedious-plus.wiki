[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRow

# Function: convertTediousArrayRow()

```ts
function convertTediousArrayRow<RT>(tediousArrayRow, rowType): Row<RT>;
```

Defined in: [utils/TediousUtils.ts:127](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L127)

Converts a `TediousArrayRow` into one of the other row types.

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

### rowType

`RT`

## Returns

[`Row`](../wiki/utils.TediousUtils.TypeAlias.Row)\<`RT`\>
