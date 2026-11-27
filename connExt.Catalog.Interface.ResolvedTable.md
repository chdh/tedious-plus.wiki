[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / ResolvedTable

# Interface: ResolvedTable

Defined in: [connExt/Catalog.ts:29](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L29)

A table name resolved by [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable).

## Properties

### catalogPrefix

```ts
catalogPrefix: string;
```

Defined in: [connExt/Catalog.ts:50](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L50)

The prefix for the catalog views of the database that contains the table, e.g. `""`, `"[otherDb]."` or `"tempdb."`.

***

### databaseId

```ts
databaseId: number;
```

Defined in: [connExt/Catalog.ts:39](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L39)

The ID of the database that contains the table.

***

### objectId

```ts
objectId: number;
```

Defined in: [connExt/Catalog.ts:34](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L34)

The object ID of the table.

***

### quotedName

```ts
quotedName: string;
```

Defined in: [connExt/Catalog.ts:45](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L45)

The quoted name of the table, for use in SQL code, e.g. `[dbo].[t1]`, `[otherDb].[dbo].[t1]` or `tempdb..[#t1]`.
The database name is only included when the original table name contains one.
