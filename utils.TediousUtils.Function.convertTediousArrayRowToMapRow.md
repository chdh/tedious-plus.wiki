[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRowToMapRow

# Function: convertTediousArrayRowToMapRow()

```ts
function convertTediousArrayRowToMapRow(tediousArrayRow): MapRow;
```

Defined in: [utils/TediousUtils.ts:175](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L175)

Converts a `TediousArrayRow` into a `MapRow`.

For duplicate column names only the first value is used.

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

## Returns

[`MapRow`](../wiki/utils.TediousUtils.TypeAlias.MapRow)
