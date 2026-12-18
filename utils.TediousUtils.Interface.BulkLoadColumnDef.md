[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / BulkLoadColumnDef

# Interface: BulkLoadColumnDef

Defined in: [utils/TediousUtils.ts:509](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L509)

The definition of a column for a bulk load.

The other fields (`length`, `precision`, `scale`, `objName`, `nullable`) are the column options of
the Tedious method `BulkLoad.addColumn()`. See the
[Tedious BulkLoad documentation](https://tediousjs.github.io/tedious/bulk-load.html).

## Properties

### columnName

```ts
columnName: string;
```

Defined in: [utils/TediousUtils.ts:514](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L514)

The column name.

***

### dataType

```ts
dataType: DataType;
```

Defined in: [utils/TediousUtils.ts:519](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L519)

The Tedious data type, e.g. `Tedious.TYPES.Int`.

***

### length?

```ts
length?: number;
```

Defined in: [utils/TediousFixes.ts:34](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousFixes.ts#L34)

#### Inherited from

`Tedious_BulkLoadColumnOptions.length`

***

### nullable?

```ts
nullable?: boolean;
```

Defined in: [utils/TediousFixes.ts:38](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousFixes.ts#L38)

#### Inherited from

`Tedious_BulkLoadColumnOptions.nullable`

***

### objName?

```ts
objName?: string;
```

Defined in: [utils/TediousFixes.ts:37](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousFixes.ts#L37)

#### Inherited from

`Tedious_BulkLoadColumnOptions.objName`

***

### precision?

```ts
precision?: number;
```

Defined in: [utils/TediousFixes.ts:35](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousFixes.ts#L35)

#### Inherited from

`Tedious_BulkLoadColumnOptions.precision`

***

### scale?

```ts
scale?: number;
```

Defined in: [utils/TediousFixes.ts:36](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousFixes.ts#L36)

#### Inherited from

`Tedious_BulkLoadColumnOptions.scale`
