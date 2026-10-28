[tedious-plus](../wiki/Home) / TediousUtils

# TediousUtils

Types and utility functions for result set rows, metadata, value data types and SQL parameters.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [JsValueDataTypes](../wiki/TediousUtils.Interface.JsValueDataTypes) | Maps the data type names (see [JsValueDataType](../wiki/TediousUtils.TypeAlias.JsValueDataType)) to the corresponding TypeScript types. |
| [RequestResult](../wiki/TediousUtils.Interface.RequestResult) | The result from executing an SQL request. |
| [RowTypes](../wiki/TediousUtils.Interface.RowTypes) | Maps the row type names (see [RowType](../wiki/TediousUtils.TypeAlias.RowType)) to the corresponding row types. |
| [SqlParamDataType](../wiki/TediousUtils.Interface.SqlParamDataType) | The SQL data type of a parameter. |
| [SqlParamDef](../wiki/TediousUtils.Interface.SqlParamDef) | A complete SQL parameter definition, with name, value and data type. |
| [SqlParamDefVariants](../wiki/TediousUtils.Interface.SqlParamDefVariants) | This structure provides variants for specifying SQL parameters. |
| [SqlParamValueAndDataType](../wiki/TediousUtils.Interface.SqlParamValueAndDataType) | The value and the SQL data type of a parameter. |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [ArrayRow](../wiki/TediousUtils.TypeAlias.ArrayRow) | A result set row as an array of column values. |
| [JsValue](../wiki/TediousUtils.TypeAlias.JsValue) | The TypeScript type for a data type name, e.g. `JsValue<"string\|null">` is `string \| null`. |
| [JsValueDataType](../wiki/TediousUtils.TypeAlias.JsValueDataType) | The name of a JavaScript value data type. Used for the `dataType` option of `ConnectionPlus.queryScalar()`. |
| [MapRow](../wiki/TediousUtils.TypeAlias.MapRow) | A result set row as a `Map` from column names to column values. |
| [ObjectRow](../wiki/TediousUtils.TypeAlias.ObjectRow) | A result set row as an object structure. |
| [ObjectRowMetadata](../wiki/TediousUtils.TypeAlias.ObjectRowMetadata) | The metadata of a result set row, with one object property per column. |
| [Row](../wiki/TediousUtils.TypeAlias.Row) | The row type for a row type name, e.g. `Row<"ArrayRow">` is [ArrayRow](../wiki/TediousUtils.TypeAlias.ArrayRow). |
| [RowMetadata](../wiki/TediousUtils.TypeAlias.RowMetadata) | The metadata of a result set row, with one array entry per column. |
| [RowType](../wiki/TediousUtils.TypeAlias.RowType) | The name of a row format. Used for the `rowType` option. |
| [TediousArrayRow](../wiki/TediousUtils.TypeAlias.TediousArrayRow) | A result set row in the format provided by the `row` event of a Tedious `Request`. |
| [TediousObjectRow](../wiki/TediousUtils.TypeAlias.TediousObjectRow) | A result set row in the format provided by the `row` event of a Tedious `Request` when `config.options.useColumnNames` is `true`. |

## Functions

| Function | Description |
| ------ | ------ |
| [deriveParamDataTypeFromValue](../wiki/TediousUtils.Function.deriveParamDataTypeFromValue) | Derives the SQL parameter data type from a JavaScript value. |
| [genParamName](../wiki/TediousUtils.Function.genParamName) | Generates an automatic parameter name. |
| [genParamNameList](../wiki/TediousUtils.Function.genParamNameList) | Returns a string with automatically generated parameter names in the form "@a,@b,@c,...". |
| [testJsValueDataType](../wiki/TediousUtils.Function.testJsValueDataType) | Verifies whether a value matches a data type. |
