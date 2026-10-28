[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSqlBatch

# Function: execSqlBatch()

```ts
function execSqlBatch(connection, request): Promise<number>;
```

Defined in: [ConnectionPromises.ts:297](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPromises.ts#L297)

Executes an SQL batch block.

This is the promisified version of `Connection.execSqlBatch()`.
It can be used e.g. to execute the blocks of an SQL script.

The SQL code runs within the scope of the session.
Changed settings and local temporary tables (`#tmp`) persist in the session across batches.

SQL parameters are not supported with `execSqlBatch()`.

## Parameters

### connection

`Connection`

An open Tedious connection.

### request

`Request`

The Tedious request to be executed.

## Returns

`Promise`\<`number`\>

A promise for the number of rows affected, or 0. The promise is rejected when the request fails.
