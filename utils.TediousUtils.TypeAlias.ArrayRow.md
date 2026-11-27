[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ArrayRow

# Type Alias: ArrayRow

```ts
type ArrayRow = any[];
```

Defined in: [utils/TediousUtils.ts:56](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L56)

A result set row as an array of column values.

Example: `[123, "abc"]`

The values are in the same order as the columns of the result set (see [ArrayRowMetadata](../wiki/utils.TediousUtils.TypeAlias.ArrayRowMetadata)).
They are the JavaScript values converted by Tedious, e.g. `number`, `string`, `boolean`, etc.

The data type `any` is used for convenience and because the type is given by the SQL query.
