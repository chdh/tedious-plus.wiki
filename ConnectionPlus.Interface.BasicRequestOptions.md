[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / BasicRequestOptions

# Interface: BasicRequestOptions

Defined in: [ConnectionPlus.ts:18](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L18)

Options that are common to all request methods of [ConnectionPlus](../wiki/ConnectionPlus.Class.ConnectionPlus).

## Properties

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [ConnectionPlus.ts:24](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/ConnectionPlus.ts#L24)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.
