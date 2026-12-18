[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportOptions

# Interface: ExportOptions

Defined in: [dataTransfer/ExportMain.ts:134](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L134)

Options for the export.

## Properties

### columns?

```ts
columns?: ExportColumnsOptions;
```

Defined in: [dataTransfer/ExportMain.ts:140](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L140)

Options for the selection and the order of the exported columns.
By default, all columns are exported in the order of the result set.

***

### format?

```ts
format?: ExportFormatTypeJsonlOptions;
```

Defined in: [dataTransfer/ExportMain.ts:147](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L147)

The export format.

#### Default Value

`{type: "jsonl"}`

***

### output

```ts
output: ExportOutputOptions;
```

Defined in: [dataTransfer/ExportMain.ts:152](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L152)

The output file or ZIP archive entry.
