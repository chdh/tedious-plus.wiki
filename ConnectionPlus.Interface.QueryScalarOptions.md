[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / QueryScalarOptions

# Interface: QueryScalarOptions\<DT\>

Defined in: [ConnectionPlus.ts:46](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L46)

Options for [ConnectionPlus.queryScalar](../wiki/ConnectionPlus.Class.ConnectionPlus#queryscalar).

## Extends

- [`CommonRequestOptions`](../wiki/ConnectionPlus.TypeAlias.CommonRequestOptions)

## Type Parameters

### DT

`DT` *extends* [`JsValueDataType`](../wiki/TediousUtils.TypeAlias.JsValueDataType) = [`JsValueDataType`](../wiki/TediousUtils.TypeAlias.JsValueDataType)

## Properties

### dataType?

```ts
dataType?: DT;
```

Defined in: [ConnectionPlus.ts:54](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L54)

The expected data type of the returned value.

The data type is verified at runtime and determines the TypeScript type of the returned value.
Without this option, the value is returned with the type `any`.

***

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

#### Inherited from

`CommonRequestOptions.paramDefArray`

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

#### Inherited from

`CommonRequestOptions.paramDefs`

***

### params?

```ts
params?: Record<string, unknown>;
```

Defined in: [TediousUtils.ts:334](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L334)

This variant is used to specify parameter names and values.

Example: `{p1: 123, p2: "abc"}`

The data types are derived from the values (see [deriveParamDataTypeFromValue](../wiki/TediousUtils.Function.deriveParamDataTypeFromValue)).

#### Inherited from

`CommonRequestOptions.params`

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

#### Inherited from

`CommonRequestOptions.paramValues`

***

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [ConnectionPlus.ts:24](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L24)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.

#### Inherited from

`CommonRequestOptions.timeoutMs`
