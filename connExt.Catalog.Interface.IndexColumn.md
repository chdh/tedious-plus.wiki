[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / IndexColumn

# Interface: IndexColumn

Defined in: [connExt/Catalog.ts:14](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L14)

A column of an index, e.g. of the primary key.

## Properties

### columnName

```ts
columnName: string;
```

Defined in: [connExt/Catalog.ts:19](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L19)

The column name.

***

### isDescendingKey

```ts
isDescendingKey: boolean;
```

Defined in: [connExt/Catalog.ts:24](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L24)

`true` if the column is sorted in descending order within the index.
