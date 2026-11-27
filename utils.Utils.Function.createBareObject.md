[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / createBareObject

# Function: createBareObject()

```ts
function createBareObject<T>(): T;
```

Defined in: [utils/Utils.ts:77](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/Utils.ts#L77)

Creates a bare object with a `null` prototype instead of a normal `Object` prototype.

## Type Parameters

### T

`T` *extends* `object` = `Record`\<`string`, `unknown`\>

## Returns

`T`
