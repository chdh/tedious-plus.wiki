[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / assert

# Function: assert()

```ts
function assert(cond, msg?): asserts cond;
```

Defined in: [utils/Utils.ts:19](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/Utils.ts#L19)

Throws an exception if the passed condition is not `true`.

This is a TypeScript assertion function. After a call, the compiler narrows `cond` to `true`.

## Parameters

### cond

`boolean`

The condition to be checked.

### msg?

`string`

An optional message for the exception.

## Returns

`asserts cond`

## Throws

Error
   If `cond` is not `true`.
