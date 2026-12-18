[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRowToObjectRow

# Function: convertTediousArrayRowToObjectRow()

```ts
function convertTediousArrayRowToObjectRow(tediousArrayRow): ObjectRow;
```

Defined in: [utils/TediousUtils.ts:148](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L148)

Converts a `TediousArrayRow` into an `ObjectRow`.

For duplicate column names only the first value is used.

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

## Returns

[`ObjectRow`](../wiki/utils.TediousUtils.TypeAlias.ObjectRow)
