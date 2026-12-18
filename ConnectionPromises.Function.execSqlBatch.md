[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSqlBatch

# Function: execSqlBatch()

```ts
function execSqlBatch(tediousConnection, request): Promise<number>;
```

Defined in: [ConnectionPromises.ts:301](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/ConnectionPromises.ts#L301)

Executes an SQL batch block.

This is the promisified version of `Connection.execSqlBatch()`.
It can be used e.g. to execute the blocks of an SQL script.

The SQL code runs within the scope of the session.
Changed settings and local temporary tables (`#tmp`) persist in the session across batches.

SQL parameters are not supported with `execSqlBatch()`.

Rows of result sets are discarded as they arrive.

## Parameters

### tediousConnection

`Connection`

An open Tedious connection.

### request

`Request`

The Tedious request to be executed.

## Returns

`Promise`\<`number`\>

A promise for the number of rows affected, or 0. The promise is rejected when the request fails.
