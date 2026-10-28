[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / RowType

# Type Alias: RowType

```ts
type RowType = 
  | "ObjectRow"
  | "ArrayRow"
  | "MapRow"
  | "TediousArrayRow"
  | "TediousObjectRow";
```

Defined in: [TediousUtils.ts:107](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L107)

The name of a row format. Used for the `rowType` option.

| Value                | Row format                                                               |
| -------------------- | ------------------------------------------------------------------------ |
| `"ObjectRow"`        | An object with one property per column (default), see [ObjectRow](../wiki/TediousUtils.TypeAlias.ObjectRow). |
| `"ArrayRow"`         | An array of column values, see [ArrayRow](../wiki/TediousUtils.TypeAlias.ArrayRow).                         |
| `"MapRow"`           | A `Map` from column names to column values, see [MapRow](../wiki/TediousUtils.TypeAlias.MapRow).          |
| `"TediousArrayRow"`  | The row array provided by Tedious, see [TediousArrayRow](../wiki/TediousUtils.TypeAlias.TediousArrayRow).          |
| `"TediousObjectRow"` | The Tedious row as an object, see [TediousObjectRow](../wiki/TediousUtils.TypeAlias.TediousObjectRow).              |
