[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRow

# Function: convertTediousArrayRow()

```ts
function convertTediousArrayRow<RT>(tediousArrayRow, rowType): Row<RT>;
```

Defined in: [utils/TediousUtils.ts:127](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L127)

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
