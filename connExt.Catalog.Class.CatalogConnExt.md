[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / CatalogConnExt

# Class: CatalogConnExt

Defined in: [connExt/Catalog.ts:81](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L81)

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

Defined in: [connExt/Catalog.ts:88](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L88)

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

Defined in: [connExt/Catalog.ts:217](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L217)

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

### getPrimaryKeyColumns()

```ts
getPrimaryKeyColumns(table): Promise<IndexColumn[]>;
```

Defined in: [connExt/Catalog.ts:170](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L170)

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

Defined in: [connExt/Catalog.ts:198](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L198)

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

Defined in: [connExt/Catalog.ts:130](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L130)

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
