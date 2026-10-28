[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / SqlParamValueAndDataType

# Interface: SqlParamValueAndDataType

Defined in: [TediousUtils.ts:301](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L301)

The value and the SQL data type of a parameter.

## Extends

- [`SqlParamDataType`](../wiki/TediousUtils.Interface.SqlParamDataType)

## Extended by

- [`SqlParamDef`](../wiki/TediousUtils.Interface.SqlParamDef)

## Properties

### length?

```ts
length?: number;
```

Defined in: [TediousUtils.ts:286](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L286)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

#### Inherited from

[`SqlParamDataType`](../wiki/TediousUtils.Interface.SqlParamDataType).[`length`](../wiki/TediousUtils.Interface.SqlParamDataType#length)

***

### precision?

```ts
precision?: number;
```

Defined in: [TediousUtils.ts:291](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L291)

The precision, for the data types `Decimal` and `Numeric`.

#### Inherited from

[`SqlParamDataType`](../wiki/TediousUtils.Interface.SqlParamDataType).[`precision`](../wiki/TediousUtils.Interface.SqlParamDataType#precision)

***

### scale?

```ts
scale?: number;
```

Defined in: [TediousUtils.ts:296](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L296)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

#### Inherited from

[`SqlParamDataType`](../wiki/TediousUtils.Interface.SqlParamDataType).[`scale`](../wiki/TediousUtils.Interface.SqlParamDataType#scale)

***

### type

```ts
type: DataType;
```

Defined in: [TediousUtils.ts:281](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L281)

The Tedious data type, e.g. `Tedious.TYPES.Int`.

#### Inherited from

[`SqlParamDataType`](../wiki/TediousUtils.Interface.SqlParamDataType).[`type`](../wiki/TediousUtils.Interface.SqlParamDataType#type)

***

### value

```ts
value: unknown;
```

Defined in: [TediousUtils.ts:306](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L306)

The parameter value. `null` or `undefined` is passed as SQL `NULL`.
