[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSql

# Function: execSql()

```ts
function execSql(connection, request): Promise<RequestResult>;
```

Defined in: [ConnectionPromises.ts:246](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L246)

Executes an SQL query and returns the result.

This is a promisified version of `Connection.execSql()`.
Output rows are buffered in an array and returned on completion.

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const result = await ConnectionPromises.execSql(connection, request);
console.log(result.rows);
```

## Parameters

### connection

`Connection`

An open Tedious connection.

### request

`Request`

The Tedious request to be executed.

## Returns

`Promise`\<[`RequestResult`](../wiki/ConnectionPromises.Interface.RequestResult)\>

A promise for the result of the request. The promise is rejected when the request fails.
