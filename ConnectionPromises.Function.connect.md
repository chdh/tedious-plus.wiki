[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / connect

# Function: connect()

```ts
function connect(connection): Promise<void>;
```

Defined in: [ConnectionPromises.ts:192](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L192)

Opens a connection to the database server.

This is the promisified version of `Connection.connect()`.

This function registers a permanent listener for the `error` event of the connection.
Therefore, unlike with plain Tedious, a fatal connection error does not crash the process
when the application has not registered its own `error` listener.
Instead, the error is thrown by the next function of this module that is called for the connection.

## Parameters

### connection

`Connection`

A newly created Tedious connection that has not yet been connected.

## Returns

`Promise`\<`void`\>

A promise that is resolved when the connection has been established and the login has completed.
