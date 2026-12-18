[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / SqlParamDataType

# Interface: SqlParamDataType

Defined in: [utils/TediousUtils.ts:299](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L299)

The SQL data type of a parameter.

## Extended by

- [`SqlParamValueAndDataType`](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType)

## Properties

### length?

```ts
length?: number;
```

Defined in: [utils/TediousUtils.ts:309](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L309)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

***

### precision?

```ts
precision?: number;
```

Defined in: [utils/TediousUtils.ts:314](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L314)

The precision, for the data types `Decimal` and `Numeric`.

***

### scale?

```ts
scale?: number;
```

Defined in: [utils/TediousUtils.ts:319](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L319)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

***

### type

```ts
type: DataType;
```

Defined in: [utils/TediousUtils.ts:304](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L304)

The Tedious data type, e.g. `Tedious.TYPES.Int`.
