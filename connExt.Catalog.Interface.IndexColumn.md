[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / IndexColumn

# Interface: IndexColumn

Defined in: [connExt/Catalog.ts:18](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L18)

A column of an index, e.g. of the primary key.

## Properties

### columnName

```ts
columnName: string;
```

Defined in: [connExt/Catalog.ts:23](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L23)

The column name.

***

### isDescendingKey

```ts
isDescendingKey: boolean;
```

Defined in: [connExt/Catalog.ts:28](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L28)

`true` if the column is sorted in descending order within the index.
