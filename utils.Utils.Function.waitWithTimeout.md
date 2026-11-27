[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / waitWithTimeout

# Function: waitWithTimeout()

```ts
function waitWithTimeout(promise, ms): Promise<boolean>;
```

Defined in: [utils/Utils.ts:44](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/Utils.ts#L44)

Waits until a promise is settled, but at most for the specified time.

## Parameters

### promise

`Promise`\<`unknown`\>

The promise to wait for. Its result value or rejection reason is ignored.

### ms

`number`

The maximum time to wait, in milliseconds.

## Returns

`Promise`\<`boolean`\>

`true` if the promise has been settled, `false` if the timeout has elapsed.
