[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / TediousObjectRow

# Type Alias: TediousObjectRow

```ts
type TediousObjectRow = Tedious_ObjectRow;
```

Defined in: [utils/TediousUtils.ts:94](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L94)

A result set row in the format provided by the `row` event of a Tedious `Request`
when `config.options.useColumnNames` is `true`.

Example:
```js
{
   col1: {value: 123, metadata: {colName: "col1", type: Tedious.TYPES.Int, ...}},
   col2: {value: "abc", metadata: {colName: "col2", type: Tedious.TYPES.VarChar, ...}}
}
```
