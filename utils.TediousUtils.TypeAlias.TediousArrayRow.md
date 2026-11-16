[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / TediousArrayRow

# Type Alias: TediousArrayRow

```ts
type TediousArrayRow = Tedious_ArrayRow;
```

Defined in: [utils/TediousUtils.ts:80](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L80)

A result set row in the format provided by the `row` event of a Tedious `Request`.

Example:
```js
[
   {value: 123, metadata: {colName: "col1", type: Tedious.TYPES.Int, ...}},
   {value: "abc", metadata: {colName: "col2", type: Tedious.TYPES.VarChar, ...}}
]
```
