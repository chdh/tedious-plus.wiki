[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / testJsValueDataType

# Function: testJsValueDataType()

```ts
function testJsValueDataType<T>(value, dataType): value is JsValue<T>;
```

Defined in: [utils/TediousUtils.ts:274](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L274)

Verifies whether a value matches a data type.

This is a TypeScript type guard. When it returns `true`, the type of `value` is narrowed accordingly.

## Type Parameters

### T

`T` *extends* [`JsValueDataType`](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)

## Parameters

### value

`unknown`

The value to be checked.

### dataType

`T`

The name of the data type.

## Returns

`value is JsValue<T>`

`true` if the value matches the data type.
