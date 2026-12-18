[tedious-plus](../wiki/Home) / [dataTransfer/ImportMain](../wiki/dataTransfer.ImportMain) / ImportTableOptions

# Interface: ImportTableOptions

Defined in: [dataTransfer/ImportMain.ts:131](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L131)

Options for the table import.

## Properties

### bulkLoad?

```ts
bulkLoad?: ImportBulkLoadOptions;
```

Defined in: [dataTransfer/ImportMain.ts:148](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L148)

Options for the bulk load, which is used to insert the rows.

***

### format?

```ts
format?: ImportFormatTypeJsonlOptions;
```

Defined in: [dataTransfer/ImportMain.ts:138](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L138)

The import format.

#### Default Value

`{type: "jsonl"}`

***

### input

```ts
input: ImportInputOptions;
```

Defined in: [dataTransfer/ImportMain.ts:143](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L143)

The input file or ZIP archive entry.
