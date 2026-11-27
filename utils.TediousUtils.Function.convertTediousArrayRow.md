[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRow

# Function: convertTediousArrayRow()

```ts
function convertTediousArrayRow<RT>(tediousArrayRow, rowType): Row<RT>;
```

Defined in: [utils/TediousUtils.ts:127](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L127)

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
