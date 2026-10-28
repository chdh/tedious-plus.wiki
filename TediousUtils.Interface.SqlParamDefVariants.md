[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / SqlParamDefVariants

# Interface: SqlParamDefVariants

Defined in: [TediousUtils.ts:325](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L325)

This structure provides variants for specifying SQL parameters.

Only one of the variants may be used.

In the SQL code, the parameters are referenced with an `@` prefix, e.g. `@p1`.

## Properties

### paramDefArray?

```ts
paramDefArray?: SqlParamDef[];
```

Defined in: [TediousUtils.ts:371](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L371)

This variant is used to specify full parameter definitions as an array.

Example:
```js
[
   {name: "p1", type: Tedious.TYPES.Int, value: 123},
   {name: "p2", type: Tedious.TYPES.NVarChar, value: "abc"}
]
```

***

### paramDefs?

```ts
paramDefs?: Record<string, SqlParamValueAndDataType>;
```

Defined in: [TediousUtils.ts:358](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L358)

This variant is used to specify full parameter definitions as an object.

Example:
```js
{
   p1: {type: Tedious.TYPES.Int, value: 123},
   p2: {type: Tedious.TYPES.NVarChar, value: "abc"}
}
```

***

### params?

```ts
params?: Record<string, unknown>;
```

Defined in: [TediousUtils.ts:334](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L334)

This variant is used to specify parameter names and values.

Example: `{p1: 123, p2: "abc"}`

The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/TediousUtils.Function.deriveParamDataTypeFromValue)).

***

### paramValues?

```ts
paramValues?: unknown[];
```

Defined in: [TediousUtils.ts:345](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L345)

This variant is used to specify only the parameter values.

Example: `[123, "abc"]`

The parameter names `a`, `b`, `c`, ... are generated (see [genParamName](../wiki/TediousUtils.Function.genParamName)), so the
parameters are referenced as `@a`, `@b`, `@c`, ... in the SQL code.
The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/TediousUtils.Function.deriveParamDataTypeFromValue)).
