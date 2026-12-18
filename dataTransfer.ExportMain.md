[tedious-plus](../wiki/Home) / dataTransfer/ExportMain

# dataTransfer/ExportMain

Main module for database data export. It provides the export options and the main export function.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [ExportColumnsOptions](../wiki/dataTransfer.ExportMain.Interface.ExportColumnsOptions) | Options for the selection and the order of the exported columns. |
| [ExportFormatTypeJsonlOptions](../wiki/dataTransfer.ExportMain.Interface.ExportFormatTypeJsonlOptions) | Options for the JSON Lines format (JSONL), with one JSON value per line. The output is encoded as UTF-8, with `\n` as the line terminator. |
| [ExportOptions](../wiki/dataTransfer.ExportMain.Interface.ExportOptions) | Options for the export. |
| [ExportOutputTypeFileOptions](../wiki/dataTransfer.ExportMain.Interface.ExportOutputTypeFileOptions) | Options for exporting into a file. An existing file is replaced. |
| [ExportOutputTypeZipOptions](../wiki/dataTransfer.ExportMain.Interface.ExportOutputTypeZipOptions) | Options for exporting into an entry (subfile) of a ZIP archive. |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [ExportFormatOptions](../wiki/dataTransfer.ExportMain.TypeAlias.ExportFormatOptions) | Options for the export format. |
| [ExportOutputOptions](../wiki/dataTransfer.ExportMain.TypeAlias.ExportOutputOptions) | Options for the export output. |

## Functions

| Function | Description |
| ------ | ------ |
| [exportRows](../wiki/dataTransfer.ExportMain.Function.exportRows) | Exports rows of tabular data, e.g. the result rows of a query, into a file. |
