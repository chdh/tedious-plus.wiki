[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportOutputTypeZipOptions

# Interface: ExportOutputTypeZipOptions

Defined in: [dataTransfer/ExportMain.ts:98](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L98)

Options for exporting into an entry (subfile) of a ZIP archive.

This uses the experimental ZIP API of Node.js.

## Properties

### entryName

```ts
entryName: string;
```

Defined in: [dataTransfer/ExportMain.ts:113](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L113)

The name of the entry within the ZIP archive.

***

### ifExists?

```ts
ifExists?: "replaceArchive" | "addEntry";
```

Defined in: [dataTransfer/ExportMain.ts:126](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L126)

What to do when the ZIP archive already exists.

- `"replaceArchive"`: The whole ZIP archive is replaced by a new archive with only this entry.
- `"addEntry"`: The entry is added to the existing ZIP archive. The export fails if the archive already
  contains an entry with the same name.

In both cases, the ZIP archive is created if it does not exist.

#### Default Value

```ts
"replaceArchive"
```

***

### type

```ts
type: "zip";
```

Defined in: [dataTransfer/ExportMain.ts:103](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L103)

The output type.

***

### zipPath

```ts
zipPath: string;
```

Defined in: [dataTransfer/ExportMain.ts:108](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L108)

The path of the ZIP archive.
