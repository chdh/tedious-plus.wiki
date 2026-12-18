[tedious-plus](../wiki/Home) / utils/TediousUtils

# utils/TediousUtils

Types and utility functions for result set rows, metadata, value data types, SQL parameters and bulk load.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [BulkLoadColumnDef](../wiki/utils.TediousUtils.Interface.BulkLoadColumnDef) | The definition of a column for a bulk load. |
| [JsValueDataTypes](../wiki/utils.TediousUtils.Interface.JsValueDataTypes) | Maps the data type names (see [JsValueDataType](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType)) to the corresponding TypeScript types. |
| [RequestResult](../wiki/utils.TediousUtils.Interface.RequestResult) | The result from executing an SQL request. |
| [RowTypes](../wiki/utils.TediousUtils.Interface.RowTypes) | Maps the row type names (see [RowType](../wiki/utils.TediousUtils.TypeAlias.RowType)) to the corresponding row types. |
| [SqlParamDataType](../wiki/utils.TediousUtils.Interface.SqlParamDataType) | The SQL data type of a parameter. |
| [SqlParamDef](../wiki/utils.TediousUtils.Interface.SqlParamDef) | A complete SQL parameter definition, with name, value and data type. |
| [SqlParamDefVariants](../wiki/utils.TediousUtils.Interface.SqlParamDefVariants) | This structure provides variants for specifying SQL parameters. |
| [SqlParamValueAndDataType](../wiki/utils.TediousUtils.Interface.SqlParamValueAndDataType) | The value and the SQL data type of a parameter. |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [ArrayRow](../wiki/utils.TediousUtils.TypeAlias.ArrayRow) | A result set row as an array of column values. |
| [ArrayRowMetadata](../wiki/utils.TediousUtils.TypeAlias.ArrayRowMetadata) | The metadata of a result set row, with one array entry per column. |
| [JsValue](../wiki/utils.TediousUtils.TypeAlias.JsValue) | The TypeScript type for a data type name, e.g. `JsValue<"string\|null">` is `string \| null`. |
| [JsValueDataType](../wiki/utils.TediousUtils.TypeAlias.JsValueDataType) | The name of a JavaScript value data type. Used for the `dataType` option of `Connection.queryScalar()`. |
| [MapRow](../wiki/utils.TediousUtils.TypeAlias.MapRow) | A result set row as a `Map` from column names to column values. |
| [ObjectRow](../wiki/utils.TediousUtils.TypeAlias.ObjectRow) | A result set row as an object structure. |
| [ObjectRowMetadata](../wiki/utils.TediousUtils.TypeAlias.ObjectRowMetadata) | The metadata of a result set row, with one object property per column. |
| [Row](../wiki/utils.TediousUtils.TypeAlias.Row) | The row type for a row type name, e.g. `Row<"ArrayRow">` is [ArrayRow](../wiki/utils.TediousUtils.TypeAlias.ArrayRow). |
| [RowType](../wiki/utils.TediousUtils.TypeAlias.RowType) | The name of a row format. Used for the `rowType` option. |
| [TediousArrayRow](../wiki/utils.TediousUtils.TypeAlias.TediousArrayRow) | A result set row in the format provided by the `row` event of a Tedious `Request`. |
| [TediousObjectRow](../wiki/utils.TediousUtils.TypeAlias.TediousObjectRow) | A result set row in the format provided by the `row` event of a Tedious `Request` when `config.options.useColumnNames` is `true`. |

## Functions

| Function | Description |
| ------ | ------ |
| [convertArrayRowToObjectRow](../wiki/utils.TediousUtils.Function.convertArrayRowToObjectRow) | Converts an `ArrayRow` into an `ObjectRow`. |
| [convertTediousArrayRow](../wiki/utils.TediousUtils.Function.convertTediousArrayRow) | Converts a `TediousArrayRow` into one of the other row types. |
| [convertTediousArrayRowToMapRow](../wiki/utils.TediousUtils.Function.convertTediousArrayRowToMapRow) | Converts a `TediousArrayRow` into a `MapRow`. |
| [convertTediousArrayRowToObjectRow](../wiki/utils.TediousUtils.Function.convertTediousArrayRowToObjectRow) | Converts a `TediousArrayRow` into an `ObjectRow`. |
| [deriveParamDataTypeFromValue](../wiki/utils.TediousUtils.Function.deriveParamDataTypeFromValue) | Derives the SQL parameter data type from a JavaScript value. |
| [genParamName](../wiki/utils.TediousUtils.Function.genParamName) | Generates an automatic parameter name. |
| [genParamNameList](../wiki/utils.TediousUtils.Function.genParamNameList) | Returns a string with automatically generated parameter names in the form "@a,@b,@c,...". |
| [testJsValueDataType](../wiki/utils.TediousUtils.Function.testJsValueDataType) | Verifies whether a value matches a data type. |
