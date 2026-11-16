[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ArrayRowMetadata

# Type Alias: ArrayRowMetadata

```ts
type ArrayRowMetadata = Tedious_ArrayRowMetadata;
```

Defined in: [utils/TediousUtils.ts:197](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L197)

The metadata of a result set row, with one array entry per column.

This is the metadata array that Tedious provides with the `columnMetadata` event of a `Request`
when `config.options.useColumnNames` is `false`, which is the case when using this package.

Example:
```js
[
   {colName: "col1", type: Tedious.TYPES.Int, ...},
   {colName: "col2", type: Tedious.TYPES.VarChar, ...}
]
```
