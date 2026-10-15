[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / RowValues

# Type Alias: RowValues

```ts
type RowValues = unknown[];
```

Defined in: [TediousUtils.ts:15](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/TediousUtils.ts#L15)

An array of column values for a data row.

The values are in the same order as the columns of the result set (see [RowMetadata](../wiki/TediousUtils.TypeAlias.RowMetadata)).
They are the JavaScript values converted by Tedious, e.g. `number`, `string`, `boolean`, etc.
