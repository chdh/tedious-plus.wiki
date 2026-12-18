[tedious-plus](../wiki/Home) / [connExt/Catalog](../wiki/connExt.Catalog) / TableRef

# Type Alias: TableRef

```ts
type TableRef = string | ResolvedTable;
```

Defined in: [connExt/Catalog.ts:65](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/Catalog.ts#L65)

A table, given by its name (see [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable)) or as an already resolved table.
Passing a resolved table avoids resolving the name again.
