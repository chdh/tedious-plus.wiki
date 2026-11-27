[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ArrayRowMetadata

# Type Alias: ArrayRowMetadata

```ts
type ArrayRowMetadata = Tedious_ArrayRowMetadata;
```

Defined in: [utils/TediousUtils.ts:197](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L197)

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
