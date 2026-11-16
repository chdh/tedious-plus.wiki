[tedious-plus](../wiki/Home) / [export/ExportMain](../wiki/export.ExportMain) / ExportColumnsOptions

# Interface: ExportColumnsOptions

Defined in: [export/ExportMain.ts:18](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L18)

Options for the selection and the order of the exported columns.

## Properties

### omitRowversion?

```ts
omitRowversion?: boolean;
```

Defined in: [export/ExportMain.ts:32](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L32)

`true` to omit columns with the data type `rowversion`.

#### Default Value

```ts
false
```

***

### orderByName?

```ts
orderByName?: boolean;
```

Defined in: [export/ExportMain.ts:25](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/export/ExportMain.ts#L25)

`true` to order the columns by name (case-insensitive), `false` to keep the order of the result set.

#### Default Value

```ts
false
```
