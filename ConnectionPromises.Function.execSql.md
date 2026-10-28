[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSql

# Function: execSql()

## Call Signature

```ts
function execSql(connection, request): Promise<RequestResult<"ObjectRow">>;
```

Defined in: [ConnectionPromises.ts:236](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPromises.ts#L236)

Executes an SQL query and returns the result.

This is a promisified version of `Connection.execSql()`.
The rows of the result set are buffered in an array and returned on completion.
The optional parameter `rowType` specifies the format of the rows (default: `"ObjectRow"`).

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const result = await ConnectionPromises.execSql(connection, request);
console.log(result.rows);
```

### Parameters

#### connection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

### Returns

`Promise`\<[`RequestResult`](../wiki/TediousUtils.Interface.RequestResult)\<`"ObjectRow"`\>\>

A promise for the result of the request. The promise is rejected when the request fails.

## Call Signature

```ts
function execSql<RT>(
   connection, 
   request, 
   rowType
): Promise<RequestResult<RT>>;
```

Defined in: [ConnectionPromises.ts:237](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPromises.ts#L237)

Executes an SQL query and returns the result.

This is a promisified version of `Connection.execSql()`.
The rows of the result set are buffered in an array and returned on completion.
The optional parameter `rowType` specifies the format of the rows (default: `"ObjectRow"`).

Usage:
```js
const request = new Tedious.Request("select name from sys.databases", () => {});
const result = await ConnectionPromises.execSql(connection, request);
console.log(result.rows);
```

### Type Parameters

#### RT

`RT` *extends* [`RowType`](../wiki/TediousUtils.TypeAlias.RowType)

### Parameters

#### connection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

#### rowType

`RT`

### Returns

`Promise`\<[`RequestResult`](../wiki/TediousUtils.Interface.RequestResult)\<`RT`\>\>

A promise for the result of the request. The promise is rejected when the request fails.
