[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / Connection

# Class: Connection

Defined in: [Connection.ts:86](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L86)

A wrapper class for the Tedious `Connection` class.

This class provides promisified methods and conveniences to work with a database connection.

Usage:
```js
await using conn = new Connection(config);
await conn.open();
const rows = await conn.queryRows("select name from sys.databases");
```

## Implements

- `AsyncDisposable`

## Constructors

### Constructor

```ts
new Connection(configOrConnection): Connection;
```

Defined in: [Connection.ts:100](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L100)

Creates a `Connection` object. The connection is not yet opened.

#### Parameters

##### configOrConnection

`Connection` \| `ConnectionConfiguration`

A Tedious connection configuration, from which a new Tedious `Connection` is created,
   or an existing Tedious `Connection` object.

#### Returns

`Connection`

## Accessors

### catalog

#### Get Signature

```ts
get catalog(): CatalogConnExt;
```

Defined in: [Connection.ts:110](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L110)

Catalog functions, e.g. for resolving table names and querying primary keys.
See [CatalogConnExt](../wiki/connExt.Catalog.Class.CatalogConnExt).

##### Returns

[`CatalogConnExt`](../wiki/connExt.Catalog.Class.CatalogConnExt)

***

### sqlScript

#### Get Signature

```ts
get sqlScript(): SqlScriptConnExt;
```

Defined in: [Connection.ts:126](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L126)

Functions for executing SQL scripts.
See [SqlScriptConnExt](../wiki/connExt.SqlScript.Class.SqlScriptConnExt).

##### Returns

[`SqlScriptConnExt`](../wiki/connExt.SqlScript.Class.SqlScriptConnExt)

***

### tediousConnection

#### Get Signature

```ts
get tediousConnection(): Connection;
```

Defined in: [Connection.ts:133](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L133)

The underlying Tedious `Connection` object.

##### Returns

`Connection`

***

### transfer

#### Get Signature

```ts
get transfer(): DataTransferConnExt;
```

Defined in: [Connection.ts:118](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L118)

Data transfer functions, e.g. for exporting query results and tables.
See [DataTransferConnExt](../wiki/connExt.DataTransfer.Class.DataTransferConnExt).

##### Returns

[`DataTransferConnExt`](../wiki/connExt.DataTransfer.Class.DataTransferConnExt)

## Methods

### \[asyncDispose\]()

```ts
[asyncDispose](): Promise<void>;
```

Defined in: [Connection.ts:160](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L160)

Closes the connection. Called implicitly at the end of the scope of an `await using` declaration.

#### Returns

`Promise`\<`void`\>

#### Implementation of

`AsyncDisposable.[asyncDispose]`

***

### bulkLoad()

```ts
bulkLoad(
   table, 
   columns, 
   rows, 
   options?
): Promise<number>;
```

Defined in: [Connection.ts:351](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L351)

Inserts rows into a table using the bulk load mechanism of SQL Server.

Usage:
```js
const rows = [[1, "abc"], [2, "def"]];
const rowCount = await conn.bulkLoad("t1", "id, name", rows);
```

#### Parameters

##### table

[`TableRef`](../wiki/connExt.Catalog.TypeAlias.TableRef)

The table name or a resolved table.

##### columns

  \| `string`
  \| `string`[]
  \| [`BulkLoadColumnDef`](../wiki/utils.TediousUtils.Interface.BulkLoadColumnDef)[]

The columns to be loaded:
   - The column names, as an array or as a comma-separated list, or `"*"` for all columns of the table.
     The data types are taken from the table definition.
     Whether the names are case-sensitive depends on the collation of the database.
   - Or the column definitions, e.g. as returned by [CatalogConnExt.getBulkLoadColumnDefs](../wiki/connExt.Catalog.Class.CatalogConnExt#getbulkloadcolumndefs).

   If the identity column is included, its values are kept. Otherwise, new identity values are generated.

##### rows

  \| `AsyncIterable`\<`Tedious_BulkLoadRow`, `any`, `any`\>
  \| `Iterable`\<`Tedious_BulkLoadRow`, `any`, `any`\>

The rows to be inserted, as a synchronous or asynchronous iterable (e.g. an array or an async generator).
   Each row is either an array of column values in the order of `columns`, or an object with the
   column names as keys, as specified in `columns` (or `objName`, if set in a column definition).

##### options?

[`BulkLoadOptions`](../wiki/Connection.TypeAlias.BulkLoadOptions)

Optional request options and Tedious bulk load options.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows inserted. The promise is rejected when the bulk load fails,
   including when the row source throws an error.

***

### close()

```ts
close(): Promise<void>;
```

Defined in: [Connection.ts:154](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L154)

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

Defined in: [Connection.ts:187](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L187)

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

[`CommonRequestOptions`](../wiki/Connection.TypeAlias.CommonRequestOptions)

Optional request options and SQL parameters.

#### Returns

`Promise`\<`number`\>

A promise for the number of rows affected. The promise is rejected when the execution fails.

***

### open()

```ts
open(): Promise<void>;
```

Defined in: [Connection.ts:144](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L144)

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

Defined in: [Connection.ts:215](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L215)

Executes an SQL query and returns the rows of the result set, together with the row count and the metadata.

All rows are buffered in memory. Use [Connection.queryIterator](../wiki/#queryiterator) to process large result sets.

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

[`QueryOptions`](../wiki/Connection.Interface.QueryOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`RequestResult`](../wiki/utils.TediousUtils.Interface.RequestResult)\<`"ObjectRow"`\>\>

A promise for the result of the query. The promise is rejected when the execution fails.

#### Call Signature

```ts
query<RT>(sql, options): Promise<RequestResult<RT>>;
```

Defined in: [Connection.ts:216](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L216)

Executes an SQL query and returns the rows of the result set, together with the row count and the metadata.

All rows are buffered in memory. Use [Connection.queryIterator](../wiki/#queryiterator) to process large result sets.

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

[`QueryOptions`](../wiki/Connection.Interface.QueryOptions)\<`RT`\> & `object`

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

Defined in: [Connection.ts:314](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L314)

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

[`QueryIteratorOptions`](../wiki/Connection.TypeAlias.QueryIteratorOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters, the row type and settings for the iterator.

##### Returns

[`AsyncRowIterator`](../wiki/AsyncRowIterator.Class.AsyncRowIterator)\<`"ObjectRow"`\>

An iterator for the rows. When the request fails, the error is thrown within the `for await` loop.

#### Call Signature

```ts
queryIterator<RT>(sql, options): AsyncRowIterator<RT>;
```

Defined in: [Connection.ts:315](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L315)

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

[`QueryOptions`](../wiki/Connection.Interface.QueryOptions)\<`RT`\> & [`AsyncRowIteratorOptions`](../wiki/AsyncRowIterator.Interface.AsyncRowIteratorOptions)\<`RT`\> & `object`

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

Defined in: [Connection.ts:242](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L242)

Executes an SQL query and returns the rows of the result set.

All rows are buffered in memory. Use [Connection.queryIterator](../wiki/#queryiterator) to process large result sets.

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

[`QueryOptions`](../wiki/Connection.Interface.QueryOptions)\<`"ObjectRow"`\>

Optional request options, SQL parameters and the row type.

##### Returns

`Promise`\<[`ObjectRow`](../wiki/utils.TediousUtils.TypeAlias.ObjectRow)[]\>

A promise for the rows. The promise is rejected when the execution fails.

#### Call Signature

```ts
queryRows<RT>(sql, options): Promise<Row<RT>[]>;
```

Defined in: [Connection.ts:243](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L243)

Executes an SQL query and returns the rows of the result set.

All rows are buffered in memory. Use [Connection.queryIterator](../wiki/#queryiterator) to process large result sets.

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

[`QueryOptions`](../wiki/Connection.Interface.QueryOptions)\<`RT`\> & `object`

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

Defined in: [Connection.ts:269](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L269)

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

[`QueryScalarOptions`](../wiki/Connection.Interface.QueryScalarOptions)\<`"any"`\>

Optional request options, SQL parameters and the expected data type.

##### Returns

`Promise`\<`any`\>

A promise for the value. The promise is rejected when the execution fails or when the
   value does not match the `dataType` option.

#### Call Signature

```ts
queryScalar<DT>(sql, options): Promise<JsValue<DT>>;
```

Defined in: [Connection.ts:270](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L270)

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

[`QueryScalarOptions`](../wiki/Connection.Interface.QueryScalarOptions)\<[`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)\> & `object`

Optional request options, SQL parameters and the expected data type.

##### Returns

`Promise`\<[`JsValue`](../wiki/utils.TediousUtils.TypeAlias.JsValue)\<`DT`\>\>

A promise for the value. The promise is rejected when the execution fails or when the
   value does not match the `dataType` option.
