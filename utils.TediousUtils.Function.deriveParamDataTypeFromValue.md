[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / deriveParamDataTypeFromValue

# Function: deriveParamDataTypeFromValue()

```ts
function deriveParamDataTypeFromValue(value): DataType;
```

Defined in: [utils/TediousUtils.ts:477](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L477)

Derives the SQL parameter data type from a JavaScript value.

| Value                        | Data type                |
| ---------------------------- | ------------------------ |
| `string`                     | `NVarChar`               |
| `number`, int32 range        | `Int`                    |
| `number`, other safe integer | `BigInt`                 |
| `number`, other              | `Float`                  |
| `bigint`                     | `BigInt`                 |
| `boolean`                    | `Bit`                    |
| `Buffer`                     | `VarBinary`              |
| `Date`                       | `DateTime2`              |
| `null`, `undefined`          | `Bit` (passed as `NULL`) |

## Parameters

### value

`unknown`

The parameter value.

## Returns

`DataType`

The Tedious data type.

## Throws

Error
   If the data type of the value is not supported.
