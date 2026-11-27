[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / TableRef

# Type Alias: TableRef

```ts
type TableRef = string | ResolvedTable;
```

Defined in: [connExt/Catalog.ts:56](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/connExt/Catalog.ts#L56)

A table, given by its name (see [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable)) or as an already resolved table.
Passing a resolved table avoids resolving the name again.
