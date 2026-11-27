[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSqlIterator

# Function: execSqlIterator()

## Call Signature

```ts
function execSqlIterator(
   tediousConnection, 
   request, 
   options?
): AsyncRowIterator<"ObjectRow">;
```

Defined in: [ConnectionPromises.ts:271](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L271)

Executes an SQL query and returns an `AsyncRowIterator` to process the result set.

This is an iterator-based variant of `Connection.execSql()`.
It returns an `AsyncIterator` that allows processing the rows as soon as they arrive from the
database server. The iteration must be completed or terminated before the next request is
executed on the connection. See [AsyncRowIterator](../wiki/AsyncRowIterator.Class.AsyncRowIterator) for details.

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const iterator = ConnectionPromises.execSqlIterator(connection, request);
for await (const row of iterator) {
   console.log(row);
}
```

### Parameters

#### tediousConnection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

#### options?

[`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\<`"ObjectRow"`\>

Optional settings for the iterator, e.g. the row type.

### Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)\<`"ObjectRow"`\>

An iterator for the result rows. When the request fails, the error is thrown within the
   `for await` loop.

## Call Signature

```ts
function execSqlIterator<RT>(
   tediousConnection, 
   request, 
   options
): AsyncRowIterator<RT>;
```

Defined in: [ConnectionPromises.ts:272](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L272)

Executes an SQL query and returns an `AsyncRowIterator` to process the result set.

This is an iterator-based variant of `Connection.execSql()`.
It returns an `AsyncIterator` that allows processing the rows as soon as they arrive from the
database server. The iteration must be completed or terminated before the next request is
executed on the connection. See [AsyncRowIterator](../wiki/AsyncRowIterator.Class.AsyncRowIterator) for details.

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const iterator = ConnectionPromises.execSqlIterator(connection, request);
for await (const row of iterator) {
   console.log(row);
}
```

### Type Parameters

#### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

### Parameters

#### tediousConnection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

#### options

[`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\<`RT`\> & `object`

Optional settings for the iterator, e.g. the row type.

### Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)\<`RT`\>

An iterator for the result rows. When the request fails, the error is thrown within the
   `for await` loop.
