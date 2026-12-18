[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / TediousObjectRow

# Type Alias: TediousObjectRow

```ts
type TediousObjectRow = Tedious_ObjectRow;
```

Defined in: [utils/TediousUtils.ts:94](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L94)

A result set row in the format provided by the `row` event of a Tedious `Request`
when `config.options.useColumnNames` is `true`.

Example:
```js
{
   col1: {value: 123, metadata: {colName: "col1", type: Tedious.TYPES.Int, ...}},
   col2: {value: "abc", metadata: {colName: "col2", type: Tedious.TYPES.VarChar, ...}}
}
```
