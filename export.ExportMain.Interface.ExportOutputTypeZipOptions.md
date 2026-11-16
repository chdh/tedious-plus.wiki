[tedious-plus](../wiki/Home) / [export/ExportMain](../wiki/export.ExportMain) / ExportOutputTypeZipOptions

# Interface: ExportOutputTypeZipOptions

Defined in: [export/ExportMain.ts:98](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L98)

Options for exporting into an entry (subfile) of a ZIP archive.

This uses the experimental ZIP API of Node.js.

## Properties

### entryName

```ts
entryName: string;
```

Defined in: [export/ExportMain.ts:113](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L113)

The name of the entry within the ZIP archive.

***

### ifExists?

```ts
ifExists?: "replaceArchive" | "addEntry";
```

Defined in: [export/ExportMain.ts:126](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L126)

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

Defined in: [export/ExportMain.ts:103](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L103)

The output type.

***

### zipPath

```ts
zipPath: string;
```

Defined in: [export/ExportMain.ts:108](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L108)

The path of the ZIP archive.
