[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / RowType

# Type Alias: RowType

```ts
type RowType = 
  | "ObjectRow"
  | "ArrayRow"
  | "MapRow"
  | "TediousArrayRow"
  | "TediousObjectRow";
```

Defined in: [utils/TediousUtils.ts:107](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L107)

The name of a row format. Used for the `rowType` option.

| Value                | Row format                                                               |
| -------------------- | ------------------------------------------------------------------------ |
| `"ObjectRow"`        | An object with one property per column (default), see [ObjectRow](../wiki/utils.TediousUtils.TypeAlias.ObjectRow). |
| `"ArrayRow"`         | An array of column values, see [ArrayRow](../wiki/utils.TediousUtils.TypeAlias.ArrayRow).                         |
| `"MapRow"`           | A `Map` from column names to column values, see [MapRow](../wiki/utils.TediousUtils.TypeAlias.MapRow).          |
| `"TediousArrayRow"`  | The row array provided by Tedious, see [TediousArrayRow](../wiki/utils.TediousUtils.TypeAlias.TediousArrayRow).          |
| `"TediousObjectRow"` | The Tedious row as an object, see [TediousObjectRow](../wiki/utils.TediousUtils.TypeAlias.TediousObjectRow).              |
