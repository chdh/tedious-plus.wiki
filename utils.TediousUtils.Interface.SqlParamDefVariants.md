[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / SqlParamDefVariants

# Interface: SqlParamDefVariants

Defined in: [utils/TediousUtils.ts:348](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L348)

This structure provides variants for specifying SQL parameters.

Only one of the variants may be used.

In the SQL code, the parameters are referenced with an `@` prefix, e.g. `@p1`.

## Properties

### paramDefArray?

```ts
paramDefArray?: SqlParamDef[];
```

Defined in: [utils/TediousUtils.ts:394](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L394)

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

Defined in: [utils/TediousUtils.ts:381](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L381)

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

Defined in: [utils/TediousUtils.ts:357](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L357)

This variant is used to specify parameter names and values.

Example: `{p1: 123, p2: "abc"}`

The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/utils.TediousUtils.Function.deriveParamDataTypeFromValue)).

***

### paramValues?

```ts
paramValues?: unknown[];
```

Defined in: [utils/TediousUtils.ts:368](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L368)

This variant is used to specify only the parameter values.

Example: `[123, "abc"]`

The parameter names `a`, `b`, `c`, ... are generated (see [genParamName](../wiki/utils.TediousUtils.Function.genParamName)), so the
parameters are referenced as `@a`, `@b`, `@c`, ... in the SQL code.
The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/utils.TediousUtils.Function.deriveParamDataTypeFromValue)).
