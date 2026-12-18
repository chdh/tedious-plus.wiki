[tedious-plus](../wiki/Home) / [Connection](../wiki/Connection) / BasicRequestOptions

# Interface: BasicRequestOptions

Defined in: [Connection.ts:23](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L23)

Options that are common to all request methods of [Connection](../wiki/Connection.Class.Connection).

## Extended by

- [`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions)

## Properties

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [Connection.ts:29](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L29)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.
