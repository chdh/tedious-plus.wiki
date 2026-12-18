[tedious-plus](../wiki/Home) / dataTransfer/ImportMain

# dataTransfer/ImportMain

Main module for database data import. It provides the import options and the main import function.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [ImportBulkLoadOptions](../wiki/dataTransfer.ImportMain.Interface.ImportBulkLoadOptions) | Options for the bulk load, which is used to insert the rows. |
| [ImportFormatTypeJsonlOptions](../wiki/dataTransfer.ImportMain.Interface.ImportFormatTypeJsonlOptions) | Options for the JSON Lines format (JSONL), with one JSON value per line, encoded as UTF-8. |
| [ImportInputTypeFileOptions](../wiki/dataTransfer.ImportMain.Interface.ImportInputTypeFileOptions) | Options for importing from a file. |
| [ImportInputTypeZipOptions](../wiki/dataTransfer.ImportMain.Interface.ImportInputTypeZipOptions) | Options for importing from an entry (subfile) of a ZIP archive. |
| [ImportTableOptions](../wiki/dataTransfer.ImportMain.Interface.ImportTableOptions) | Options for the table import. |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [ImportFormatOptions](../wiki/dataTransfer.ImportMain.TypeAlias.ImportFormatOptions) | Options for the import format. |
| [ImportInputOptions](../wiki/dataTransfer.ImportMain.TypeAlias.ImportInputOptions) | Options for the import input. |

## Functions

| Function | Description |
| ------ | ------ |
| [importTable](../wiki/dataTransfer.ImportMain.Function.importTable) | Imports rows of tabular data from a file into a database table. |
