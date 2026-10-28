[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / ObjectRowMetadata

# Type Alias: ObjectRowMetadata

```ts
type ObjectRowMetadata = Tedious_ObjectRowMetadata;
```

Defined in: [TediousUtils.ts:190](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L190)

The metadata of a result set row, with one object property per column.

This is the metadata object that Tedious would have sent with the `columnMetadata` event of a `Request`
when `config.options.useColumnNames` was set.

Example:
```js
{
   col1: {colName: "col1", type: Tedious.TYPES.Int, ...},
   col2: {colName: "col2", type: Tedious.TYPES.VarChar, ...}
}
```
