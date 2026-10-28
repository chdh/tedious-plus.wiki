[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / SqlParamDataType

# Interface: SqlParamDataType

Defined in: [TediousUtils.ts:276](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L276)

The SQL data type of a parameter.

## Extended by

- [`SqlParamValueAndDataType`](../wiki/TediousUtils.Interface.SqlParamValueAndDataType)

## Properties

### length?

```ts
length?: number;
```

Defined in: [TediousUtils.ts:286](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L286)

The length, for string and binary data types (e.g. `NVarChar`, `VarBinary`).

***

### precision?

```ts
precision?: number;
```

Defined in: [TediousUtils.ts:291](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L291)

The precision, for the data types `Decimal` and `Numeric`.

***

### scale?

```ts
scale?: number;
```

Defined in: [TediousUtils.ts:296](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L296)

The scale, for the data types `Decimal`, `Numeric`, `Time`, `DateTime2` and `DateTimeOffset`.

***

### type

```ts
type: DataType;
```

Defined in: [TediousUtils.ts:281](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L281)

The Tedious data type, e.g. `Tedious.TYPES.Int`.
