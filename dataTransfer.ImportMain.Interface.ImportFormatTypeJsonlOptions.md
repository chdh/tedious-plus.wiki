[tedious-plus](../wiki/Home) / [dataTransfer/ImportMain](../wiki/dataTransfer.ImportMain) / ImportFormatTypeJsonlOptions

# Interface: ImportFormatTypeJsonlOptions

Defined in: [dataTransfer/ImportMain.ts:29](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L29)

Options for the JSON Lines format (JSONL), with one JSON value per line, encoded as UTF-8.

Both row shapes of the export are supported (see `ExportFormatTypeJsonlOptions` in the module `ExportMain`):

- A header line with an array of column names, followed by lines with arrays of column values.
- Lines with objects. The column names are taken from the keys of the first object, so the first object
  must contain all keys. Keys that are omitted in later objects are imported as `NULL`.

Blank lines and comment lines (starting with `//`) are skipped.

The column values are expected in the representation written by the export. In addition, `bigint` values
can be given as numbers, and date/time values without a time zone are interpreted as UTC.

## Properties

### type

```ts
type: "jsonl";
```

Defined in: [dataTransfer/ImportMain.ts:34](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L34)

The format type.
