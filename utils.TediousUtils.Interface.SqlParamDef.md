[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / SqlParamDef

# Interface: SqlParamDef

Defined in: [utils/TediousUtils.ts:334](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L334)

A complete SQL parameter definition, with name, value and data type.

## Extends

- [`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType)

## Properties

### length?

```ts
length?: number;
```

Defined in: [utils/TediousUtils.ts:309](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L309)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType).[`length`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType#length)

***

### name

```ts
name: string;
```

Defined in: [utils/TediousUtils.ts:339](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L339)

The parameter name, without the `@` prefix.

***

### precision?

```ts
precision?: number;
```

Defined in: [utils/TediousUtils.ts:314](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L314)

The precision, for the data types `Decimal` and `Numeric`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType).[`precision`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType#precision)

***

### scale?

```ts
scale?: number;
```

Defined in: [utils/TediousUtils.ts:319](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L319)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType).[`scale`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType#scale)

***

### type

```ts
type: DataType;
```

Defined in: [utils/TediousUtils.ts:304](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L304)

The Tedious data type, e.g. `Tedious.TYPES.Int`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType).[`type`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType#type)

***

### value

```ts
value: unknown;
```

Defined in: [utils/TediousUtils.ts:329](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L329)

The parameter value. `null` or `undefined` is passed as SQL `NULL`.

#### Inherited from

[`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType).[`value`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType#value)
