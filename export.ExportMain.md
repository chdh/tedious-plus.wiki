[tedious-plus](../wiki/Home) / export/ExportMain

# export/ExportMain

Main module for database data export. It provides the export options and the main export function.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [ExportColumnsOptions](../wiki/export.ExportMain.Interface.ExportColumnsOptions) | Options for the selection and the order of the exported columns. |
| [ExportFormatTypeJsonlOptions](../wiki/export.ExportMain.Interface.ExportFormatTypeJsonlOptions) | Options for the JSON Lines format (JSONL), with one JSON value per line. |
| [ExportOptions](../wiki/export.ExportMain.Interface.ExportOptions) | Options for the export. |
| [ExportOutputTypeFileOptions](../wiki/export.ExportMain.Interface.ExportOutputTypeFileOptions) | Options for exporting into a file. An existing file is replaced. |
| [ExportOutputTypeZipOptions](../wiki/export.ExportMain.Interface.ExportOutputTypeZipOptions) | Options for exporting into an entry (subfile) of a ZIP archive. |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [ExportFormatOptions](../wiki/export.ExportMain.TypeAlias.ExportFormatOptions) | Options for the export format. |
| [ExportOutputOptions](../wiki/export.ExportMain.TypeAlias.ExportOutputOptions) | Options for the export output. |

## Functions

| Function | Description |
| ------ | ------ |
| [exportRows](../wiki/export.ExportMain.Function.exportRows) | Exports rows of tabular data, e.g. the result rows of a query, into a file. |
