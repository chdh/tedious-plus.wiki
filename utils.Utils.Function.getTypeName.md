[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / getTypeName

# Function: getTypeName()

```ts
function getTypeName(value): string;
```

Defined in: [utils/Utils.ts:61](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/Utils.ts#L61)

Returns the name of the data type of a value, for use in error messages.

For objects, the name of the constructor is returned (e.g. "Date"), or "object" if there is none.
For other values, the result of `typeof` is returned.

## Parameters

### value

`unknown`

## Returns

`string`
