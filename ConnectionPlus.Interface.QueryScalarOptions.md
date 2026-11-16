[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / QueryScalarOptions

# Interface: QueryScalarOptions\<DT\>

Defined in: [ConnectionPlus.ts:47](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L47)

Options for [ConnectionPlus.queryScalar](../wiki/ConnectionPlus.Class.ConnectionPlus#queryscalar).

## Extends

- [`CommonRequestOptions`](../wiki/ConnectionPlus.TypeAlias.CommonRequestOptions)

## Type Parameters

### DT

`DT` *extends* [`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType) = [`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)

## Properties

### dataType?

```ts
dataType?: DT;
```

Defined in: [ConnectionPlus.ts:55](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L55)

The expected data type of the returned value.

The data type is verified at runtime and determines the TypeScript type of the returned value.
Without this option, the value is returned with the type `any`.

***

### paramDefArray?

```ts
paramDefArray?: SqlParamDef[];
```

Defined in: [utils/TediousUtils.ts:394](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L394)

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

Defined in: [utils/TediousUtils.ts:381](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L381)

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

Defined in: [utils/TediousUtils.ts:357](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L357)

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

Defined in: [utils/TediousUtils.ts:368](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L368)

This variant is used to specify only the parameter values.

Example: `[123, "abc"]`

The parameter names `a`, `b`, `c`, ... are generated (see [genParamName](../wiki/utils.TediousUtils.Function.genParamName)), so the
parameters are referenced as `@a`, `@b`, `@c`, ... in the SQL code.
The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/utils.TediousUtils.Function.deriveParamDataTypeFromValue)).

#### Inherited from

`CommonRequestOptions.paramValues`

***

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [ConnectionPlus.ts:25](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L25)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.

#### Inherited from

`CommonRequestOptions.timeoutMs`
