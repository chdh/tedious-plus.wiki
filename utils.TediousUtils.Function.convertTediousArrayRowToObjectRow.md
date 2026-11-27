[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / convertTediousArrayRowToObjectRow

# Function: convertTediousArrayRowToObjectRow()

```ts
function convertTediousArrayRowToObjectRow(tediousArrayRow): ObjectRow;
```

Defined in: [utils/TediousUtils.ts:148](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L148)

Converts a `TediousArrayRow` into an `ObjectRow`.

For duplicate column names only the first value is used.

## Parameters

### tediousArrayRow

`Tedious_ArrayRow`

## Returns

[`ObjectRow`](../wiki/utils.TediousUtils.TypeAlias.ObjectRow)
