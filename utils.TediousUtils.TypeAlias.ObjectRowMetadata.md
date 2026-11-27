[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ObjectRowMetadata

# Type Alias: ObjectRowMetadata

```ts
type ObjectRowMetadata = Tedious_ObjectRowMetadata;
```

Defined in: [utils/TediousUtils.ts:213](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L213)

The metadata of a result set row, with one object property per column.

This is the metadata object that Tedious would have sent with the `columnMetadata` event of a `Request`
when `config.options.useColumnNames` was `true`.

Example:
```js
{
   col1: {colName: "col1", type: Tedious.TYPES.Int, ...},
   col2: {colName: "col2", type: Tedious.TYPES.VarChar, ...}
}
```
