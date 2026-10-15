[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSqlIterator

# Function: execSqlIterator()

```ts
function execSqlIterator(
   connection, 
   request, 
   options?
): AsyncRowIterator;
```

Defined in: [ConnectionPromises.ts:278](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L278)

Executes an SQL query and returns an `AsyncRowIterator` to process the result set.

This is a promisified version of `Connection.execSql()`.
This variant returns an `AsyncIterator` that allows processing the rows as soon
as they arrive from the database server.

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const iterator = ConnectionPromises.execSqlIterator(connection, request);
for await (const row of iterator) {
   console.log(row);
}
```

## Parameters

### connection

`Connection`

An open Tedious connection.

### request

`Request`

The Tedious request to be executed.

### options?

`Partial`\<[`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\>

Optional settings for the iterator.

## Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)

An iterator for the result rows. When the request fails, the error is thrown within the
   `for await` loop.
