[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportOptions

# Interface: ExportOptions

Defined in: [dataTransfer/ExportMain.ts:136](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L136)

Options for the export.

## Properties

### columns?

```ts
columns?: ExportColumnsOptions;
```

Defined in: [dataTransfer/ExportMain.ts:142](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L142)

Options for the selection and the order of the exported columns.
By default, all columns are exported in the order of the result set.

***

### format?

```ts
format?: ExportFormatTypeJsonlOptions;
```

Defined in: [dataTransfer/ExportMain.ts:149](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L149)

The export format.

#### Default Value

`{type: "jsonl"}`

***

### output

```ts
output: ExportOutputOptions;
```

Defined in: [dataTransfer/ExportMain.ts:154](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L154)

The output file.
