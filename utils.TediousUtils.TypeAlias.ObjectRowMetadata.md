[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ObjectRowMetadata

# Type Alias: ObjectRowMetadata

```ts
type ObjectRowMetadata = Tedious_ObjectRowMetadata;
```

Defined in: [utils/TediousUtils.ts:213](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L213)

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
