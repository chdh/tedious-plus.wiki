[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / assert

# Function: assert()

```ts
function assert(cond, msg?): asserts cond;
```

Defined in: [utils/Utils.ts:21](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/Utils.ts#L21)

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
