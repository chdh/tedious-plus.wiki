[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / getTypeName

# Function: getTypeName()

```ts
function getTypeName(value): string;
```

Defined in: [utils/Utils.ts:63](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/Utils.ts#L63)

Returns the name of the data type of a value, for use in error messages.

For objects, the name of the constructor is returned (e.g. "Date"), or "object" if there is none.
For other values, the result of `typeof` is returned.

## Parameters

### value

`unknown`

## Returns

`string`
