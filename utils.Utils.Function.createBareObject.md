[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / createBareObject

# Function: createBareObject()

```ts
function createBareObject<T>(): T;
```

Defined in: [utils/Utils.ts:79](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/Utils.ts#L79)

Creates a bare object with a `null` prototype instead of a normal `Object` prototype.

## Type Parameters

### T

`T` *extends* `object` = `Record`\<`string`, `unknown`\>

## Returns

`T`
