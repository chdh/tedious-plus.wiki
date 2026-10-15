[tedious-plus](../wiki/Home) / [AsyncRowIterator](../wiki/AsyncRowIterator) / AsyncRowIterator

# Class: AsyncRowIterator

Defined in: [AsyncRowIterator.ts:68](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L68)

An async iterator for the result rows of a Tedious `Request`.

The iterator must be created before the request is executed, so that it does not miss any events of
the request. The request can then be executed, e.g. with `connection.execSql()`.

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const iterator = new AsyncRowIterator(request);
connection.execSql(request);
for await (const row of iterator) {
   console.log(row);
}
```

The type declarations of the current Tedious version require a completion callback for the
`Request` constructor. The dummy callback `() => {}` in the example above can be omitted once
Tedious makes it optional.

Behavior:

- Each row is delivered as an array of column values (see [RowValues](../wiki/TediousUtils.TypeAlias.RowValues)).
- Only the first result set of the request is processed. Additional result sets are ignored.
- The rows received from the server are buffered in an internal FIFO. When the FIFO is full, the
  request is paused until enough rows have been consumed (see [AsyncRowIteratorOptions.fifoSize](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions#fifosize)).
- When the request fails, e.g. because of an SQL error, the rows received before the error are delivered
  first. Then the error is thrown within the `for await` loop, i.e. the promise returned by `next()` is
  rejected.
- When the `for await` loop is exited early (by `break`, `return` or an exception), the request is
  canceled. The loop exit waits until the request has completed, so that the connection can be used for
  the next request immediately afterwards.

Requirements:

The connection options `useColumnNames`, `rowCollectionOnDone` and `rowCollectionOnRequestCompletion`
must not be set. Otherwise the iteration fails with an error.

## Constructors

### Constructor

```ts
new AsyncRowIterator(request, options?): AsyncRowIterator;
```

Defined in: [AsyncRowIterator.ts:82](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L82)

Creates a row iterator for a Tedious request.

#### Parameters

##### request

`Request`

The Tedious request whose result rows are to be iterated.

##### options?

`Partial`\<[`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\>

Optional settings for the iterator.

#### Returns

`AsyncRowIterator`

## Accessors

### fifoRowCount

#### Get Signature

```ts
get fifoRowCount(): number;
```

Defined in: [AsyncRowIterator.ts:97](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L97)

Returns the number of rows that have been received from the server, but not yet delivered by the
iterator. These rows are stored in the internal FIFO row buffer.

##### Returns

`number`

***

### metadata

#### Get Signature

```ts
get metadata(): RowMetadata;
```

Defined in: [AsyncRowIterator.ts:108](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L108)

Returns the column metadata of the first result set.

The metadata is guaranteed to be available when the first row is delivered.

##### Throws

Error
   If the metadata has not yet been received.

##### Returns

[`RowMetadata`](../wiki/TediousUtils.TypeAlias.RowMetadata)

***

### rowCount

#### Get Signature

```ts
get rowCount(): number;
```

Defined in: [AsyncRowIterator.ts:90](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L90)

Returns the number of rows that have been delivered by the iterator so far.

##### Returns

`number`

## Methods

### \[asyncDispose\]()

```ts
asyncDispose: Promise<void>;
```

Defined in: [AsyncRowIterator.ts:151](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L151)

Terminates the iteration. This method is called implicitly at the end of the scope of an
`await using` declaration.

If the request is still active, it is canceled. The returned promise is resolved when the request
has completed, so that the connection can be used for the next request immediately afterwards.
This has the same effect as exiting a `for await` loop early.

A request that has not yet been executed is left untouched.
If a canceled request does not complete within a safety timeout, the returned promise is resolved
anyway. The connection then remains in a non-ready state and the next request on it fails.

Usage:
```js
await using iterator = ConnectionPromises.execSqlIterator(connection, request);
const metadata = await iterator.getMetadata();
...
```

#### Returns

`Promise`\<`void`\>

***

### \[asyncIterator\]()

```ts
asyncIterator: AsyncIterator<RowValues>;
```

Defined in: [AsyncRowIterator.ts:129](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L129)

Returns the `AsyncIterator` for the rows. This method is called implicitly by a `for await` loop.

The same iterator object is returned on each call.

#### Returns

`AsyncIterator`\<[`RowValues`](../wiki/TediousUtils.TypeAlias.RowValues)\>

***

### getMetadata()

```ts
getMetadata(): Promise<RowMetadata>;
```

Defined in: [AsyncRowIterator.ts:121](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/AsyncRowIterator.ts#L121)

Returns a promise for the column metadata of the first result set.

The returned promise is resolved as soon as the metadata has been received, which is before
the first row is delivered. It is rejected if the request completes without producing a
result set, e.g. because of an error, because the SQL statement does not produce a result
set, or because the iteration has been terminated early.

#### Returns

`Promise`\<[`RowMetadata`](../wiki/TediousUtils.TypeAlias.RowMetadata)\>
