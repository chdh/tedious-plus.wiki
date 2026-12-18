[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportOutputTypeZipOptions

# Interface: ExportOutputTypeZipOptions

Defined in: [dataTransfer/ExportMain.ts:96](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L96)

Options for exporting into an entry (subfile) of a ZIP archive.

## Properties

### entryName

```ts
entryName: string;
```

Defined in: [dataTransfer/ExportMain.ts:111](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L111)

The name of the entry within the ZIP archive.

***

### ifExists?

```ts
ifExists?: "replaceArchive" | "addEntry";
```

Defined in: [dataTransfer/ExportMain.ts:124](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L124)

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

Defined in: [dataTransfer/ExportMain.ts:101](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L101)

The output type.

***

### zipPath

```ts
zipPath: string;
```

Defined in: [dataTransfer/ExportMain.ts:106](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L106)

The path of the ZIP archive.
