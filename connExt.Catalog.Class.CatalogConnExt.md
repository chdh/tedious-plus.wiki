[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / CatalogConnExt

# Class: CatalogConnExt

Defined in: [connExt/Catalog.ts:90](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L90)

Catalog functions for a database connection.

This class is accessed via [Connection.catalog](../wiki/Connection.Class.Connection#catalog).

Usage:
```js
const pkColumns = await conn.catalog.getPrimaryKeyColumns("dbo.t1");
await conn.catalog.dropTable("#tmp", true);
```

## Constructors

### Constructor

```ts
new CatalogConnExt(connection): CatalogConnExt;
```

Defined in: [connExt/Catalog.ts:97](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L97)

Creates a `CatalogConnExt` object. Applications use [Connection.catalog](../wiki/Connection.Class.Connection#catalog) instead.

#### Parameters

##### connection

[`Connection`](../wiki/Connection.Class.Connection)

#### Returns

`CatalogConnExt`

## Methods

### dropTable()

```ts
dropTable(tableName, mayNotExist?): Promise<void>;
```

Defined in: [connExt/Catalog.ts:264](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L264)

Drops a table.

#### Parameters

##### tableName

`string`

The name of the table. It is inserted unchanged into the `drop table` statement.

##### mayNotExist?

`boolean` = `false`

`true` to ignore that the table does not exist.

#### Returns

`Promise`\<`void`\>

***

### getBulkLoadColumnDefs()

```ts
getBulkLoadColumnDefs(table, columnNames?): Promise<BulkLoadColumnDef[]>;
```

Defined in: [connExt/Catalog.ts:245](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L245)

Returns the column definitions for a bulk load, derived from the column metadata of a table.

#### Parameters

##### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

##### columnNames?

`string` \| `string`[]

The names of the columns, as an array or as a comma-separated list, or `"*"` for all columns of the table.
   The default is `"*"`.

#### Returns

`Promise`\<[`BulkLoadColumnDef`](../wiki/utils.TediousUtils.Interface.BulkLoadColumnDef)[]\>

A promise for the column definitions, in the order of the specified columns.

***

### getColumnMetadata()

```ts
getColumnMetadata(table, columnNames?): Promise<Tedious_ArrayRowMetadata>;
```

Defined in: [connExt/Catalog.ts:227](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L227)

Returns the column metadata of a table, in the same format as the metadata of a query result.

The metadata is retrieved by executing `select top 0 <columns> from <table>`.

#### Parameters

##### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

##### columnNames?

`string` \| `string`[]

The names of the columns, as an array or as a comma-separated list, or `"*"` for all columns of the table.
   The default is `"*"`.

#### Returns

`Promise`\<`Tedious_ArrayRowMetadata`\>

A promise for the column metadata, in the order of the specified columns.

***

### getPrimaryKeyColumns()

```ts
getPrimaryKeyColumns(table): Promise<IndexColumn[]>;
```

Defined in: [connExt/Catalog.ts:182](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L182)

Returns the primary key columns of a table, in the order of the key.

#### Parameters

##### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

#### Returns

`Promise`\<[`IndexColumn`](../wiki/connExt.Catalog.Interface.IndexColumn)[]\>

A promise for the primary key columns, or an empty array if the table has no primary key.

***

### getPrimaryKeyColumnsSql()

```ts
getPrimaryKeyColumnsSql(table): Promise<string>;
```

Defined in: [connExt/Catalog.ts:210](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L210)

Returns the primary key columns of a table as an SQL column list, e.g. `[c], [a] desc`.
The column list can be used in an `order by` clause.

#### Parameters

##### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

#### Returns

`Promise`\<`string`\>

A promise for the column list, or an empty string if the table has no primary key.

***

### resolveTable()

```ts
resolveTable(tableName): Promise<ResolvedTable>;
```

Defined in: [connExt/Catalog.ts:139](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L139)

Resolves a table name.

Supported are user-defined tables of the current database, tables of another database on the same server,
and temporary tables. The table name is written as in SQL, e.g. `t1`, `dbo.t1`, `[otherDb].[dbo].[t1]` or `#t1`.

#### Parameters

##### tableName

`string`

The name of the table.

#### Returns

`Promise`\<[`ResolvedTable`](../wiki/connExt.Catalog.Interface.ResolvedTable)\>

A promise for the resolved table. The promise is rejected when the table does not exist or is not accessible.
