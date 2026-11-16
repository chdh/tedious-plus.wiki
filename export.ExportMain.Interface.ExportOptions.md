[tedious-plus](../wiki/Home) / [export/ExportMain](../wiki/export.ExportMain) / ExportOptions

# Interface: ExportOptions

Defined in: [export/ExportMain.ts:136](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L136)

Options for the export.

## Properties

### columns?

```ts
columns?: ExportColumnsOptions;
```

Defined in: [export/ExportMain.ts:142](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L142)

Options for the selection and the order of the exported columns.
By default, all columns are exported in the order of the result set.

***

### format?

```ts
format?: ExportFormatTypeJsonlOptions;
```

Defined in: [export/ExportMain.ts:149](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L149)

The export format.

#### Default Value

`{type: "jsonl"}`

***

### output

```ts
output: ExportOutputOptions;
```

Defined in: [export/ExportMain.ts:154](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L154)

The output file.
