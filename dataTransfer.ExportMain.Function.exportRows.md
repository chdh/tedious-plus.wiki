[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / exportRows

# Function: exportRows()

```ts
function exportRows(
   rowSource, 
   metadata, 
   options
): Promise<number>;
```

Defined in: [dataTransfer/ExportMain.ts:216](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L216)

Exports rows of tabular data, e.g. the result rows of a query, into a file.

This is the function used by `DataTransferConnExt.exportQuery()`. It can be used directly to export rows
from another source. When the export fails, the state of the output file is undefined.

## Parameters

### rowSource

`AsyncIterable`\<[`ArrayRow`](../wiki/utils.TediousUtils.TypeAlias.ArrayRow)\>

The rows to be exported, as arrays of column values.

### metadata

`Tedious_ArrayRowMetadata`

The metadata of the columns.

### options

[`ExportOptions`](../wiki/dataTransfer.ExportMain.Interface.ExportOptions)

The output file or ZIP archive entry, and optional settings for the columns and the format.

## Returns

`Promise`\<`number`\>

A promise for the number of rows exported.
