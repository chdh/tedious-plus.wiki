[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / connect

# Function: connect()

```ts
function connect(tediousConnection): Promise<void>;
```

Defined in: [ConnectionPromises.ts:181](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/ConnectionPromises.ts#L181)

Opens a connection to the database server.

This is the promisified version of `Connection.connect()`.

This function registers a permanent listener for the `error` event of the connection.
Therefore, unlike with plain Tedious, a fatal connection error does not crash the process
when the application has not registered its own `error` listener.
Instead, the error is thrown by the next function of this module that is called for the connection.

## Parameters

### tediousConnection

`Connection`

A newly created Tedious connection that has not yet been connected.

## Returns

`Promise`\<`void`\>

A promise that is resolved when the connection has been established and the login has completed.
