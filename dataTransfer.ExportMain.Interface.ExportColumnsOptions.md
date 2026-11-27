[tedious-plus](../wiki/Home) / [dataTransfer/ExportMain](../wiki/dataTransfer.ExportMain) / ExportColumnsOptions

# Interface: ExportColumnsOptions

Defined in: [dataTransfer/ExportMain.ts:18](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L18)

Options for the selection and the order of the exported columns.

## Properties

### omitRowversion?

```ts
omitRowversion?: boolean;
```

Defined in: [dataTransfer/ExportMain.ts:32](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L32)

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

Defined in: [dataTransfer/ExportMain.ts:25](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/dataTransfer/ExportMain.ts#L25)

`true` to order the columns by name (case-insensitive), `false` to keep the order of the result set.

#### Default Value

```ts
false
```
