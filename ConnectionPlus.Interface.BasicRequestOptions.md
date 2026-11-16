[tedious-plus](../wiki/Home) / [ConnectionPlus](../wiki/ConnectionPlus) / BasicRequestOptions

# Interface: BasicRequestOptions

Defined in: [ConnectionPlus.ts:19](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L19)

Options that are common to all request methods of [ConnectionPlus](../wiki/ConnectionPlus.Class.ConnectionPlus).

## Properties

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [ConnectionPlus.ts:25](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/ConnectionPlus.ts#L25)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.
