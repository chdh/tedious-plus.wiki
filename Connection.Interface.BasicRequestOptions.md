[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / BasicRequestOptions

# Interface: BasicRequestOptions

Defined in: [Connection.ts:20](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/Connection.ts#L20)

Options that are common to all request methods of [Connection](../wiki/Connection.Class.Connection).

## Properties

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [Connection.ts:26](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/Connection.ts#L26)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.
