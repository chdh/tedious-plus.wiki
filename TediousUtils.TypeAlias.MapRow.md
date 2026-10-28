[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / MapRow

# Type Alias: MapRow

```ts
type MapRow = Map<string, any>;
```

Defined in: [TediousUtils.ts:67](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L67)

A result set row as a `Map` from column names to column values.

Example: `Map {"col1" => 123, "col2" => "abc"}`

For duplicate column names, only the first value is used.

The data type `any` is used for convenience and because the type is given by the SQL query.
