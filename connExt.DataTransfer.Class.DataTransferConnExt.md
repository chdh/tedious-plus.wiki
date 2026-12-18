[tedious-plus](../wiki/Home) / [connExt/DataTransfer](../wiki/connExt.DataTransfer) / DataTransferConnExt

# Class: DataTransferConnExt

Defined in: [connExt/DataTransfer.ts:27](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/DataTransfer.ts#L27)

Data transfer functions for a database connection.

This class is accessed via [Connection.transfer](../wiki/Connection.Class.Connection#transfer).

## Constructors

### Constructor

```ts
new DataTransferConnExt(connection): DataTransferConnExt;
```

Defined in: [connExt/DataTransfer.ts:34](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/DataTransfer.ts#L34)

Creates a `DataTransferConnExt` object. Applications use [Connection.transfer](../wiki/Connection.Class.Connection#transfer) instead.

#### Parameters

##### connection

[`Connection`](../wiki/Connection.Class.Connection)

#### Returns

`DataTransferConnExt`

## Methods

### exportQuery()

```ts
exportQuery(sql, options): Promise<number>;
```

Defined in: [connExt/DataTransfer.ts:63](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/DataTransfer.ts#L63)

Executes an SQL query and exports the rows of the result set into a file or into an entry of a ZIP archive.

The rows are written as they arrive from the server, so large result sets can be exported without
buffering them in memory. The output format is JSON Lines (JSONL), with one line per row
(see [ExportMain.ExportFormatTypeJsonlOptions](../wiki/dataTransfer.ExportMain.Interface.ExportFormatTypeJsonlOptions)).

Usage:
```js
await conn.transfer.exportQuery("select * from t1", {output: {type: "file", path: "t1.jsonl"}});
await conn.transfer.exportQuery("select * from t2", {output: {type: "zip", zipPath: "export.zip", entryName: "t2.jsonl", ifExists: "addEntry"}});
```

The Tedious connection option `useUTC` must not be set to `false`.

When the export fails, the state of the output file is undefined. It may be incomplete or invalid.

#### Parameters

##### sql

`string`

The SQL query to be executed.

##### options

[`ExportQueryOptions`](../wiki/connExt.DataTransfer.TypeAlias.ExportQueryOptions)

The output file, optional settings for the columns and the format, request options and SQL parameters.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows exported. The promise is rejected when the query or the export fails.

***

### exportTable()

```ts
exportTable(tableName, options): Promise<number>;
```

Defined in: [connExt/DataTransfer.ts:92](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/DataTransfer.ts#L92)

Exports the rows of a table into a file or into an entry of a ZIP archive.

The rows are exported in the order of the primary key. Unlike with [DataTransferConnExt.exportQuery](../wiki/#exportquery),
the columns are ordered by name and `rowversion` columns are omitted by default
(options `columns.orderByName` and `columns.omitRowversion`). Otherwise, the notes of `exportQuery()` apply.

Supported are user-defined tables of the current database, tables of another database on the same server,
and temporary tables (see `CatalogConnExt.resolveTable()`).

Usage:
```js
await conn.transfer.exportTable("dbo.t1", {output: {type: "file", path: "t1.jsonl"}});
```

#### Parameters

##### tableName

`string`

The name of the table, e.g. `t1`, `dbo.t1` or `#t1`.

##### options

[`ExportTableOptions`](../wiki/connExt.DataTransfer.TypeAlias.ExportTableOptions)

The output file, optional settings for the columns and the format, and request options.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows exported. The promise is rejected when the table is not found or the export fails.

***

### importTable()

```ts
importTable(tableName, options): Promise<number>;
```

Defined in: [connExt/DataTransfer.ts:133](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/DataTransfer.ts#L133)

Imports rows from a file or from an entry of a ZIP archive into an existing table.

The input format is JSON Lines (JSONL), as written by [DataTransferConnExt.exportTable](../wiki/#exporttable)
(see [ImportMain.ImportFormatTypeJsonlOptions](../wiki/dataTransfer.ImportMain.Interface.ImportFormatTypeJsonlOptions)). The columns are matched by name. Columns of the table
that are not contained in the input get their default values. The values of identity columns are kept.

The rows are inserted with a single bulk load. When the import fails, no rows are inserted.

Usage:
```js
await conn.transfer.importTable("dbo.t1", {input: {type: "file", path: "t1.jsonl"}});
await conn.transfer.importTable("dbo.t2", {input: {type: "zip", zipPath: "export.zip", entryName: "t2.jsonl"}});
```

The Tedious connection option `useUTC` must not be set to `false`.

Supported are user-defined tables of the current database, tables of another database on the same server,
and temporary tables (see `CatalogConnExt.resolveTable()`).

#### Parameters

##### tableName

`string`

The name of the table, e.g. `t1`, `dbo.t1` or `#t1`.

##### options

[`ImportTableOptions`](../wiki/dataTransfer.ImportMain.Interface.ImportTableOptions)

The input file or ZIP archive entry, and optional settings for the format and the bulk load.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows imported. The promise is rejected when the table is not found or the import fails.
