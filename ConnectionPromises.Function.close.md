[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / close

# Function: close()

```ts
function close(tediousConnection): Promise<void>;
```

Defined in: [ConnectionPromises.ts:210](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L210)

Closes a connection.

This is the promisified version of `Connection.close()`.
A request that is still active on the connection is completed by Tedious with an error.

Connection errors are ignored. The returned promise is always resolved, even if the connection
has failed before.

## Parameters

### tediousConnection

`Connection`

The Tedious connection to be closed.

## Returns

`Promise`\<`void`\>

A promise that is resolved when the connection has ended.
   If the connection is already closed, the promise is resolved immediately.
