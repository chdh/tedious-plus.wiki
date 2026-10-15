[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / RowMetadata

# Type Alias: RowMetadata

```ts
type RowMetadata = Tedious_ColumnMetadata[];
```

Defined in: [TediousUtils.ts:22](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/TediousUtils.ts#L22)

The column metadata of a result set row, with one entry per column.

This is the metadata array that Tedious provides with the `columnMetadata` event of a `Request`.
