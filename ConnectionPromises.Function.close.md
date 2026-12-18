[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / close

# Function: close()

```ts
function close(tediousConnection): Promise<void>;
```

Defined in: [ConnectionPromises.ts:212](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/ConnectionPromises.ts#L212)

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
