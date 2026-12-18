[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execBulkLoad

# Function: execBulkLoad()

```ts
function execBulkLoad(
   tediousConnection, 
   bulkLoad, 
   rows
): Promise<number>;
```

Defined in: [ConnectionPromises.ts:333](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/ConnectionPromises.ts#L333)

Inserts rows into a table using the bulk load mechanism of SQL Server.

This is the promisified version of `Connection.execBulkLoad()`.

Usage:
```js
const bulkLoad = connection.newBulkLoad("MyTable", () => {});
bulkLoad.addColumn("id", Tedious.TYPES.Int, {nullable: false});
bulkLoad.addColumn("name", Tedious.TYPES.NVarChar, {length: 50, nullable: true});
const rows = [[1, "one"], {id: 2, name: "two"}];
const rowCount = await ConnectionPromises.execBulkLoad(connection, bulkLoad, rows);
```

## Parameters

### tediousConnection

`Connection`

An open Tedious connection.

### bulkLoad

`BulkLoad`

A Tedious `BulkLoad` object created with `Connection.newBulkLoad()`, with the columns already added.

### rows

  \| `AsyncIterable`\<`Tedious_BulkLoadRow`, `any`, `any`\>
  \| `Iterable`\<`Tedious_BulkLoadRow`, `any`, `any`\>

The rows to be inserted, as a synchronous or asynchronous iterable (e.g. an array or an async generator).
   Each row is either an array of column values or an object with the column names as keys.

## Returns

`Promise`\<`number`\>

A promise for the number of rows inserted. The promise is rejected when the bulk load fails,
   including when the row source throws an error.
