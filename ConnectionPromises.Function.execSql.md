[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / execSql

# Function: execSql()

## Call Signature

```ts
function execSql(tediousConnection, request): Promise<RequestResult<"ObjectRow">>;
```

Defined in: [ConnectionPromises.ts:236](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L236)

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

#### tediousConnection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

### Returns

`Promise`\<[`RequestResult`](../wiki/utils.TediousUtils.Interface.RequestResult)\<`"ObjectRow"`\>\>

A promise for the result of the request. The promise is rejected when the request fails.

## Call Signature

```ts
function execSql<RT>(
   tediousConnection, 
   request, 
   rowType
): Promise<RequestResult<RT>>;
```

Defined in: [ConnectionPromises.ts:237](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L237)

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

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

### Parameters

#### tediousConnection

`Connection`

An open Tedious connection.

#### request

`Request`

The Tedious request to be executed.

#### rowType

`RT`

### Returns

`Promise`\<[`RequestResult`](../wiki/utils.TediousUtils.Interface.RequestResult)\<`RT`\>\>

A promise for the result of the request. The promise is rejected when the request fails.
