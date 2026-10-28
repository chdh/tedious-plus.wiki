[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / deriveParamDataTypeFromValue

# Function: deriveParamDataTypeFromValue()

```ts
function deriveParamDataTypeFromValue(value): DataType;
```

Defined in: [TediousUtils.ts:454](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L454)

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
