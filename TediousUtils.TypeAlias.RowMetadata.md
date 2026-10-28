[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / RowMetadata

# Type Alias: RowMetadata

```ts
type RowMetadata = Tedious_ArrayRowMetadata;
```

Defined in: [TediousUtils.ts:174](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L174)

The metadata of a result set row, with one array entry per column.

This is the metadata array that Tedious provides with the `columnMetadata` event of a `Request`.

Example:
```js
[
   {colName: "col1", type: Tedious.TYPES.Int, ...},
   {colName: "col2", type: Tedious.TYPES.VarChar, ...}
]
```
