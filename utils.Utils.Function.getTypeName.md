[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / getTypeName

# Function: getTypeName()

```ts
function getTypeName(value): string;
```

Defined in: [utils/Utils.ts:61](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/Utils.ts#L61)

Returns the name of the data type of a value, for use in error messages.

For objects, the name of the constructor is returned (e.g. "Date"), or "object" if there is none.
For other values, the result of `typeof` is returned.

## Parameters

### value

`unknown`

## Returns

`string`
