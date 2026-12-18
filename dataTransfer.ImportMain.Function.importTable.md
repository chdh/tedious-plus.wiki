[tedious-plus](../wiki/Home) / [dataTransfer/ImportMain](../wiki/dataTransfer.ImportMain) / importTable

# Function: importTable()

```ts
function importTable(
   conn, 
   table, 
   options
): Promise<number>;
```

Defined in: [dataTransfer/ImportMain.ts:203](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L203)

Imports rows of tabular data from a file into a database table.

This is the function used by `DataTransferConnExt.importTable()`.

## Parameters

### conn

[`Connection`](../wiki/Connection.Class.Connection)

The database connection.

### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

### options

[`ImportTableOptions`](../wiki/dataTransfer.ImportMain.Interface.ImportTableOptions)

The input file or ZIP archive entry, and optional settings for the format and the bulk load.

## Returns

`Promise`\<`number`\>

A promise for the number of rows imported.
