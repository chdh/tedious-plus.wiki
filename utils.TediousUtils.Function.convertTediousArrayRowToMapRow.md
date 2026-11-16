[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRowToMapRow

# Function: convertTediousArrayRowToMapRow()

```ts
function convertTediousArrayRowToMapRow(tediousArrayRow): MapRow;
```

Defined in: [utils/TediousUtils.ts:175](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L175)

Converts a `TediousArrayRow` into a `MapRow`.

For duplicate column names only the first value is used.

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

## Returns

[`MapRow`](../wiki/utils.TediousUtils.TypeAlias.MapRow)
