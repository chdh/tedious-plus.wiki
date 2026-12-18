[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRowToMapRow

# Function: convertTediousArrayRowToMapRow()

```ts
function convertTediousArrayRowToMapRow(tediousArrayRow): MapRow;
```

Defined in: [utils/TediousUtils.ts:175](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L175)

Converts a `TediousArrayRow` into a `MapRow`.

For duplicate column names only the first value is used.

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

## Returns

[`MapRow`](../wiki/utils.TediousUtils.TypeAlias.MapRow)
