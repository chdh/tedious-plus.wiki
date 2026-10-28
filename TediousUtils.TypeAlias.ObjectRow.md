[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / ObjectRow

# Type Alias: ObjectRow

```ts
type ObjectRow = Record<string, any>;
```

Defined in: [TediousUtils.ts:44](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L44)

A result set row as an object structure.

Example: `{col1: 123, col2: "abc"}`

For duplicate column names, only the first value is used.

The value data type `any` is used for convenience and because the type is given by the SQL query.
