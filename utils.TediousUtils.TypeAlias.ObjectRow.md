[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / ObjectRow

# Type Alias: ObjectRow

```ts
type ObjectRow = Record<string, any>;
```

Defined in: [utils/TediousUtils.ts:44](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L44)

A result set row as an object structure.

Example: `{col1: 123, col2: "abc"}`

For duplicate column names, only the first value is used.

The value data type `any` is used for convenience and because the type is given by the SQL query.
