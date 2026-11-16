[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / MapRow

# Type Alias: MapRow

```ts
type MapRow = Map<string, any>;
```

Defined in: [utils/TediousUtils.ts:67](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L67)

A result set row as a `Map` from column names to column values.

Example: `Map {"col1" => 123, "col2" => "abc"}`

For duplicate column names, only the first value is used.

The data type `any` is used for convenience and because the type is given by the SQL query.
