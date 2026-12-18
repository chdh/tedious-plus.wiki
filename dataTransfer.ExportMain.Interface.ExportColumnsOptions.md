[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportColumnsOptions

# Interface: ExportColumnsOptions

Defined in: [dataTransfer/ExportMain.ts:17](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L17)

Options for the selection and the order of the exported columns.

## Properties

### omitRowversion?

```ts
omitRowversion?: boolean;
```

Defined in: [dataTransfer/ExportMain.ts:31](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L31)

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

Defined in: [dataTransfer/ExportMain.ts:24](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ExportMain.ts#L24)

`true` to order the columns by name (case-insensitive and accent-insensitive), `false` to keep the order of the result set.

#### Default Value

```ts
false
```
