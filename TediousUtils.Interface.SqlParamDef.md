[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / SqlParamDef

# Interface: SqlParamDef

Defined in: [TediousUtils.ts:311](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L311)

A complete SQL parameter definition, with name, value and data type.

## Extends

- [`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType)

## Properties

### length?

```ts
length?: number;
```

Defined in: [TediousUtils.ts:286](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L286)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType).[`length`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType#length)

***

### name

```ts
name: string;
```

Defined in: [TediousUtils.ts:316](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L316)

The parameter name, without the `@` prefix.

***

### precision?

```ts
precision?: number;
```

Defined in: [TediousUtils.ts:291](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L291)

The precision, for the data types `Decimal` and `Numeric`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType).[`precision`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType#precision)

***

### scale?

```ts
scale?: number;
```

Defined in: [TediousUtils.ts:296](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L296)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType).[`scale`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType#scale)

***

### type

```ts
type: DataType;
```

Defined in: [TediousUtils.ts:281](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L281)

The Tedious data type, e.g. `Tedious.TYPES.Int`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType).[`type`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType#type)

***

### value

```ts
value: unknown;
```

Defined in: [TediousUtils.ts:306](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L306)

The parameter value. `null` or `undefined` is passed as SQL `NULL`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType).[`value`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType#value)
