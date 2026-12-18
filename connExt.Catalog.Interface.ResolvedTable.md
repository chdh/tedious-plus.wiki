[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / ResolvedTable

# Interface: ResolvedTable

Defined in: [connExt/Catalog.ts:33](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L33)

A table name resolved by [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable).

## Properties

### catalogPrefix

```ts
catalogPrefix: string;
```

Defined in: [connExt/Catalog.ts:54](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L54)

The prefix for the catalog views of the database that contains the table, e.g. `""`, `"[otherDb]."` or `"tempdb."`.

***

### databaseId

```ts
databaseId: number;
```

Defined in: [connExt/Catalog.ts:43](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L43)

The ID of the database that contains the table.

***

### objectId

```ts
objectId: number;
```

Defined in: [connExt/Catalog.ts:38](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L38)

The object ID of the table.

***

### originalName

```ts
originalName: string;
```

Defined in: [connExt/Catalog.ts:59](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L59)

The table name that was passed to [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable), e.g. for use in error messages.

***

### quotedName

```ts
quotedName: string;
```

Defined in: [connExt/Catalog.ts:49](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L49)

The quoted name of the table, for use in SQL code, e.g. `[dbo].[t1]`, `[otherDb].[dbo].[t1]` or `tempdb..[#t1]`.
The database name is only included when the original table name contains one.
