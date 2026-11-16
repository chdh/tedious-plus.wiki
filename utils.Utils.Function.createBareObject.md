[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / createBareObject

# Function: createBareObject()

```ts
function createBareObject<T>(): T;
```

Defined in: [utils/Utils.ts:77](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/Utils.ts#L77)

Creates a bare object with a `null` prototype instead of a normal `Object` prototype.

## Type Parameters

### T

`T` *extends* `object` = `Record`\<`string`, `unknown`\>

## Returns

`T`
