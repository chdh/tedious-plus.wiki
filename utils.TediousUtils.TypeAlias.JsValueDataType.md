[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / JsValueDataType

# Type Alias: JsValueDataType

```ts
type JsValueDataType = 
  | "number"
  | "string"
  | "boolean"
  | "bigint"
  | "object"
  | "Date"
  | "Buffer"
  | "number|null"
  | "string|null"
  | "boolean|null"
  | "bigint|null"
  | "object|null"
  | "Date|null"
  | "Buffer|null"
  | "any"
  | "unknown";
```

Defined in: [utils/TediousUtils.ts:227](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L227)

The name of a JavaScript value data type. Used for the `dataType` option of `Connection.queryScalar()`.

- `"number"`, `"string"`, `"boolean"`, `"bigint"`: A value of this primitive type.
- `"object"`: Any object, but not `null`.
- `"Date"`, `"Buffer"`: An instance of this class.
- `"number|null"`, `"string|null"`, `"boolean|null"`, `"bigint|null"`, `"object|null"`, `"Date|null"`,
  `"Buffer|null"`: Same as the data type without `|null`, but `null` is also accepted.
- `"any"`, `"unknown"`: Any value. The value is not checked. The TypeScript type is `any` or `unknown`.
