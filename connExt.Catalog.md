[tedious-plus](../wiki/Home) / connExt/Catalog

# connExt/Catalog

Catalog functions for tables, e.g. for resolving table names and querying primary keys.

## Classes

| Class | Description |
| ------ | ------ |
| [CatalogConnExt](../wiki/connExt.Catalog.Class.CatalogConnExt) | Catalog functions for a database connection. |

## Interfaces

| Interface | Description |
| ------ | ------ |
| [IndexColumn](../wiki/connExt.Catalog.Interface.IndexColumn) | A column of an index, e.g. of the primary key. |
| [ResolvedTable](../wiki/connExt.Catalog.Interface.ResolvedTable) | A table name resolved by [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable). |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [TableRef](../wiki/connExt.Catalog.TypeAlias.TableRef) | A table, given by its name (see [CatalogConnExt.resolveTable](../wiki/connExt.Catalog.Class.CatalogConnExt#resolvetable)) or as an already resolved table. Passing a resolved table avoids resolving the name again. |
