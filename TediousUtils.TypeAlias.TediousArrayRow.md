[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / TediousArrayRow

# Type Alias: TediousArrayRow

```ts
type TediousArrayRow = Tedious_ArrayRow;
```

Defined in: [TediousUtils.ts:80](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L80)

A result set row in the format provided by the `row` event of a Tedious `Request`.

Example:
```js
[
   {value: 123, metadata: {colName: "col1", type: Tedious.TYPES.Int, ...}},
   {value: "abc", metadata: {colName: "col2", type: Tedious.TYPES.VarChar, ...}}
]
```
