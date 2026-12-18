[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / QueryOptions

# Interface: QueryOptions\<RT\>

Defined in: [Connection.ts:39](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L39)

Options for [Connection.query](../wiki/Connection.Class.Connection#query) and [Connection.queryRows](../wiki/Connection.Class.Connection#queryrows).

## Extends

- [`CommonRequestOptions`](../wiki/Connection.TypeAlias.CommonRequestOptions)

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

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

#### Inherited from

`CommonRequestOptions.paramDefArray`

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

#### Inherited from

`CommonRequestOptions.paramDefs`

***

### params?

```ts
params?: Record<string, unknown>;
```

Defined in: [utils/TediousUtils.ts:357](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L357)

This variant is used to specify parameter names and values.

Example: `{p1: 123, p2: "abc"}`

The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/utils.TediousUtils.Function.deriveParamDataTypeFromValue)).

#### Inherited from

`CommonRequestOptions.params`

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

#### Inherited from

`CommonRequestOptions.paramValues`

***

### rowType?

```ts
rowType?: RT;
```

Defined in: [Connection.ts:46](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L46)

The format of the returned rows.

#### Default Value

```ts
"ObjectRow"
```

***

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [Connection.ts:29](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L29)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.

#### Inherited from

`CommonRequestOptions.timeoutMs`
