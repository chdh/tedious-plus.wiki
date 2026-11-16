[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / SqlParamValueAndDataType

# Interface: SqlParamValueAndDataType

Defined in: [utils/TediousUtils.ts:324](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L324)

The value and the SQL data type of a parameter.

## Extends

- [`SqlParamDataType`](../wiki/utils.TediousUtils.Interface.SqlParamDataType)

## Extended by

- [`SqlParamDef`](../wiki/utils.TediousUtils.Interface.SqlParamDef)

## Properties

### length?

```ts
length?: number;
```

Defined in: [utils/TediousUtils.ts:309](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L309)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

#### Inherited from

[`SqlParamDataType`](../wiki/utils.TediousUtils.Interface.SqlParamDataType).[`length`](../wiki/utils.TediousUtils.Interface.SqlParamDataType#length)

***

### precision?

```ts
precision?: number;
```

Defined in: [utils/TediousUtils.ts:314](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L314)

The precision, for the data types `Decimal` and `Numeric`.

#### Inherited from

[`SqlParamDataType`](../wiki/utils.TediousUtils.Interface.SqlParamDataType).[`precision`](../wiki/utils.TediousUtils.Interface.SqlParamDataType#precision)

***

### scale?

```ts
scale?: number;
```

Defined in: [utils/TediousUtils.ts:319](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L319)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

#### Inherited from

[`SqlParamDataType`](../wiki/utils.TediousUtils.Interface.SqlParamDataType).[`scale`](../wiki/utils.TediousUtils.Interface.SqlParamDataType#scale)

***

### type

```ts
type: DataType;
```

Defined in: [utils/TediousUtils.ts:304](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L304)

The Tedious data type, e.g. `Tedious.TYPES.Int`.

#### Inherited from

[`SqlParamDataType`](../wiki/utils.TediousUtils.Interface.SqlParamDataType).[`type`](../wiki/utils.TediousUtils.Interface.SqlParamDataType#type)

***

### value

```ts
value: unknown;
```

Defined in: [utils/TediousUtils.ts:329](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L329)

The parameter value. `null` or `undefined` is passed as SQL `NULL`.
