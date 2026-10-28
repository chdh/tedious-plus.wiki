[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / TediousObjectRow

# Type Alias: TediousObjectRow

```ts
type TediousObjectRow = Tedious_ObjectRow;
```

Defined in: [TediousUtils.ts:94](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L94)

A result set row in the format provided by the `row` event of a Tedious `Request`
when `config.options.useColumnNames` is `true`.

Example:
```js
{
   col1: {value: 123, metadata: {colName: "col1", type: Tedious.TYPES.Int, ...}},
   col2: {value: "abc", metadata: {colName: "col2", type: Tedious.TYPES.VarChar, ...}}
}
```
