[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertArrayRowToObjectRow

# Function: convertArrayRowToObjectRow()

```ts
function convertArrayRowToObjectRow(arrayRow, metadata): ObjectRow;
```

Defined in: [utils/TediousUtils.ts:161](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L161)

Converts an `ArrayRow` into an `ObjectRow`.

For duplicate column names only the first value is used.

## Parameters

### arrayRow

[`ArrayRow`](../wiki/utils.TediousUtils.TypeAlias.ArrayRow)

### metadata

`Tedious_ArrayRowMetadata`

## Returns

[`ObjectRow`](../wiki/utils.TediousUtils.TypeAlias.ObjectRow)
