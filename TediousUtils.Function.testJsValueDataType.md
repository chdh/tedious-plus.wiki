[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / testJsValueDataType

# Function: testJsValueDataType()

```ts
function testJsValueDataType<T>(value, dataType): value is JsValue<T>;
```

Defined in: [TediousUtils.ts:251](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L251)

Verifies whether a value matches a data type.

This is a TypeScript type guard. When it returns `true`, the type of `value` is narrowed accordingly.

## Type Parameters

### T

`T` *extends* [`JsValueDataType`](../wiki/TediousUtils.TypeAlias.JsValueDataType)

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
