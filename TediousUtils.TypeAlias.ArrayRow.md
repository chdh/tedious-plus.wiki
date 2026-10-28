[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / ArrayRow

# Type Alias: ArrayRow

```ts
type ArrayRow = any[];
```

Defined in: [TediousUtils.ts:56](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L56)

A result set row as an array of column values.

Example: `[123, "abc"]`

The values are in the same order as the columns of the result set (see [RowMetadata](../wiki/TediousUtils.TypeAlias.RowMetadata)).
They are the JavaScript values converted by Tedious, e.g. `number`, `string`, `boolean`, etc.

The data type `any` is used for convenience and because the type is given by the SQL query.
