[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / ConnectionPlus

# Class: ConnectionPlus

Defined in: [ConnectionPlus.ts:79](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L79)

A wrapper class for the Tedious `Connection` class.

This class provides promisified methods and conveniences to work with a database connection.

Usage:
```js
await using conn = new ConnectionPlus(config);
await conn.open();
const rows = await conn.queryRows("select name from sys.databases");
```

## Implements

- `AsyncDisposable`

## Constructors

### Constructor

```ts
new ConnectionPlus(configOrConnection): ConnectionPlus;
```

Defined in: [ConnectionPlus.ts:90](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L90)

Creates a `ConnectionPlus` object. The connection is not yet opened.

#### Parameters

##### configOrConnection

`Connection` \| `ConnectionConfiguration`

A Tedious connection configuration, from which a new Tedious `Connection` is created,
   or an existing Tedious `Connection` object.

#### Returns

`ConnectionPlus`

## Accessors

### connection

#### Get Signature

```ts
get connection(): Connection;
```

Defined in: [ConnectionPlus.ts:99](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L99)

The underlying Tedious `Connection` object.

##### Returns

`Connection`

## Methods

### \[asyncDispose\]()

```ts
[asyncDispose](): Promise<void>;
```

Defined in: [ConnectionPlus.ts:126](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L126)

Closes the connection. Called implicitly at the end of the scope of an `await using` declaration.

#### Returns

`Promise`\<`void`\>

#### Implementation of

`AsyncDisposable.[asyncDispose]`

***

### close()

```ts
close(): Promise<void>;
```

Defined in: [ConnectionPlus.ts:120](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L120)

Closes the connection.

#### Returns

`Promise`\<`void`\>

A promise that is resolved when the connection has ended. The promise is always resolved,
   even if the connection has failed before.

***

### execSql()

```ts
execSql(sql, options?): Promise<number>;
```

Defined in: [ConnectionPlus.ts:153](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L153)

Executes SQL code that does not return a result set, e.g. `insert`, `update` or DDL statements.

Without parameters, the SQL code is executed as a batch (Tedious `Connection.execSqlBatch()`) in the
scope of the session. Changed settings and local temporary tables (`#tmp`) persist in the session.

With parameters, the SQL code is executed with `sp_executesql` (Tedious `Connection.execSql()`)
in a nested scope. Local temporary tables created by the SQL code are dropped when it finishes,
and most changed settings are restored.

Usage:
```js
await conn.execSql("insert into t1 (id, name) values (@id, @name)", {params: {id: 123, name: "abc"}});
```

#### Parameters

##### sql

`string`

The SQL code to be executed.

##### options?

[`CommonRequestOptions`](../wiki/ConnectionPlus.TypeAlias.CommonRequestOptions)

Optional request options and SQL parameters.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows affected. The promise is rejected when the execution fails.

***

### exportQuery()

```ts
exportQuery(sql, options): Promise<number>;
```

Defined in: [ConnectionPlus.ts:312](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L312)

Executes an SQL query and exports the rows of the result set into a file or into an entry of a ZIP archive.

The rows are written as they arrive from the server, so large result sets can be exported without
buffering them in memory. The output format is JSON Lines (JSONL), with one line per row
(see [ExportMain.ExportFormatTypeJsonlOptions](../wiki/export.ExportMain.Interface.ExportFormatTypeJsonlOptions)).

Usage:
```js
await conn.exportQuery("select * from t1", {output: {type: "file", path: "t1.jsonl"}});
await conn.exportQuery("select * from t2", {output: {type: "zip", zipPath: "export.zip", entryName: "t2.jsonl", ifExists: "addEntry"}});
```

The Tedious connection option `useUTC` must not be set to `false`.

When the export fails, the state of the output file is undefined. It may be incomplete or invalid.

#### Parameters

##### sql

`string`

The SQL query to be executed.

##### options

[`ExportQueryOptions`](../wiki/ConnectionPlus.TypeAlias.ExportQueryOptions)

The output file, optional settings for the columns and the format, request options and SQL parameters.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows exported. The promise is rejected when the query or the export fails.

***

### open()

```ts
open(): Promise<void>;
```

Defined in: [ConnectionPlus.ts:110](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L110)

Opens the connection to the database server.

See [ConnectionPromises.connect](../wiki/ConnectionPromises.Function.connect) for details.

#### Returns

`Promise`\<`void`\>

A promise that is resolved when the connection has been established and the login has completed.

***

### query()

#### Call Signature

```ts
query(sql, options?): Promise<RequestResult<"ObjectRow">>;
```

Defined in: [ConnectionPlus.ts:181](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L181)

Executes an SQL query and returns the rows of the result set, together with the row count and the metadata.

All rows are buffered in memory. Use [ConnectionPlus.queryIterator](../wiki/#queryiterator) to process large result sets.

Usage:
```js
const result = await conn.query("select * from t1 where id = @id", {params: {id: 123}});
console.log(result.metadata, result.rows);
```

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options?

[`QueryOptions`](../wiki/ConnectionPlus.Interface.QueryOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`RequestResult`](../wiki/utils.TediousUtils.Interface.RequestResult)\<`"ObjectRow"`\>\>

A promise for the result of the query. The promise is rejected when the execution fails.

#### Call Signature

```ts
query<RT>(sql, options): Promise<RequestResult<RT>>;
```

Defined in: [ConnectionPlus.ts:182](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L182)

Executes an SQL query and returns the rows of the result set, together with the row count and the metadata.

All rows are buffered in memory. Use [ConnectionPlus.queryIterator](../wiki/#queryiterator) to process large result sets.

Usage:
```js
const result = await conn.query("select * from t1 where id = @id", {params: {id: 123}});
console.log(result.metadata, result.rows);
```

##### Type Parameters

###### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options

[`QueryOptions`](../wiki/ConnectionPlus.Interface.QueryOptions)\<`RT`\> & `object`

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`RequestResult`](../wiki/utils.TediousUtils.Interface.RequestResult)\<`RT`\>\>

A promise for the result of the query. The promise is rejected when the execution fails.

***

### queryIterator()

#### Call Signature

```ts
queryIterator(sql, options?): AsyncRowIterator<"ObjectRow">;
```

Defined in: [ConnectionPlus.ts:280](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L280)

Executes an SQL query and returns an iterator to process the rows as soon as they arrive from the server.

Usage:
```js
for await (const row of conn.queryIterator("select id, name from t1")) {
   console.log(row);
}
```

Only one request can be active on a connection. The iteration must be completed or terminated before
the next request is executed on the connection. Exiting the `for await` loop early terminates it.
See [AsyncRowIterator](../wiki/AsyncRowIterator.Class.AsyncRowIterator) for details.

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options?

[`QueryIteratorOptions`](../wiki/ConnectionPlus.TypeAlias.QueryIteratorOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters, the row type and settings for the iterator.

##### Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)\<`"ObjectRow"`\>

An iterator for the rows. When the request fails, the error is thrown within the `for await` loop.

#### Call Signature

```ts
queryIterator<RT>(sql, options): AsyncRowIterator<RT>;
```

Defined in: [ConnectionPlus.ts:281](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L281)

Executes an SQL query and returns an iterator to process the rows as soon as they arrive from the server.

Usage:
```js
for await (const row of conn.queryIterator("select id, name from t1")) {
   console.log(row);
}
```

Only one request can be active on a connection. The iteration must be completed or terminated before
the next request is executed on the connection. Exiting the `for await` loop early terminates it.
See [AsyncRowIterator](../wiki/AsyncRowIterator.Class.AsyncRowIterator) for details.

##### Type Parameters

###### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options

[`QueryOptions`](../wiki/ConnectionPlus.Interface.QueryOptions)\<`RT`\> & [`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\<`RT`\> & `object`

Optional request options, SQL parameters, the row type and settings for the iterator.

##### Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)\<`RT`\>

An iterator for the rows. When the request fails, the error is thrown within the `for await` loop.

***

### queryRows()

#### Call Signature

```ts
queryRows(sql, options?): Promise<ObjectRow[]>;
```

Defined in: [ConnectionPlus.ts:208](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L208)

Executes an SQL query and returns the rows of the result set.

All rows are buffered in memory. Use [ConnectionPlus.queryIterator](../wiki/#queryiterator) to process large result sets.

Usage:
```js
const objectRows = await conn.queryRows("select id, name from t1");
// Output: [ { id: 123, name: 'abc' }, ... ]
const arrayRows = await conn.queryRows("select id, name from t1", {rowType: "ArrayRow"});
// Output: [ [ 123, 'abc' ], ... ]
```

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options?

[`QueryOptions`](../wiki/ConnectionPlus.Interface.QueryOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`ObjectRow`](../wiki/utils.TediousUtils.TypeAlias.ObjectRow)[]\>

A promise for the rows. The promise is rejected when the execution fails.

#### Call Signature

```ts
queryRows<RT>(sql, options): Promise<Row<RT>[]>;
```

Defined in: [ConnectionPlus.ts:209](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L209)

Executes an SQL query and returns the rows of the result set.

All rows are buffered in memory. Use [ConnectionPlus.queryIterator](../wiki/#queryiterator) to process large result sets.

Usage:
```js
const objectRows = await conn.queryRows("select id, name from t1");
// Output: [ { id: 123, name: 'abc' }, ... ]
const arrayRows = await conn.queryRows("select id, name from t1", {rowType: "ArrayRow"});
// Output: [ [ 123, 'abc' ], ... ]
```

##### Type Parameters

###### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options

[`QueryOptions`](../wiki/ConnectionPlus.Interface.QueryOptions)\<`RT`\> & `object`

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`Row`](../wiki/utils.TediousUtils.TypeAlias.Row)\<`RT`\>[]\>

A promise for the rows. The promise is rejected when the execution fails.

***

### queryScalar()

#### Call Signature

```ts
queryScalar(sql, options?): Promise<any>;
```

Defined in: [ConnectionPlus.ts:235](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L235)

Executes an SQL query and returns a single value, i.e. the first column of the first row of the result set.

If the result set is empty, `null` is returned.

Without the `dataType` option, the value is returned with the type `any`, because its type is given
by the SQL expression. With the `dataType` option, the data type of the value is verified at runtime.

Usage:
```js
const count = await conn.queryScalar("select count(*) from t1", {dataType: "number"});
```

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options?

[`QueryScalarOptions`](../wiki/ConnectionPlus.Interface.QueryScalarOptions)\<`"any"`\>

Optional request options, SQL parameters and the expected data type.

##### Returns

`Promise`\<`any`\>

A promise for the value. The promise is rejected when the execution fails or when the
   value does not match the `dataType` option.

#### Call Signature

```ts
queryScalar<DT>(sql, options): Promise<JsValue<DT>>;
```

Defined in: [ConnectionPlus.ts:236](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L236)

Executes an SQL query and returns a single value, i.e. the first column of the first row of the result set.

If the result set is empty, `null` is returned.

Without the `dataType` option, the value is returned with the type `any`, because its type is given
by the SQL expression. With the `dataType` option, the data type of the value is verified at runtime.

Usage:
```js
const count = await conn.queryScalar("select count(*) from t1", {dataType: "number"});
```

##### Type Parameters

###### DT

`DT` *extends* [`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)

##### Parameters

###### sql

`string`

The SQL query to be executed.

###### options

[`QueryScalarOptions`](../wiki/ConnectionPlus.Interface.QueryScalarOptions)\<[`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)\> & `object`

Optional request options, SQL parameters and the expected data type.

##### Returns

`Promise`\<[`JsValue`](../wiki/utils.TediousUtils.TypeAlias.JsValue)\<`DT`\>\>

A promise for the value. The promise is rejected when the execution fails or when the
   value does not match the `dataType` option.
