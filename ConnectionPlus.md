[tedious-plus](../wiki/Home) / ConnectionPlus

# ConnectionPlus

This module provides an enhanced `Connection` for communicating with the database server.

## Classes

| Class | Description |
| ------ | ------ |
| [ConnectionPlus](../wiki/ConnectionPlus.Class.ConnectionPlus) | A wrapper class for the Tedious `Connection` class. |

## Interfaces

| Interface | Description |
| ------ | ------ |
| [BasicRequestOptions](../wiki/ConnectionPlus.Interface.BasicRequestOptions) | Options that are common to all request methods of [ConnectionPlus](../wiki/ConnectionPlus.Class.ConnectionPlus). |
| [QueryOptions](../wiki/ConnectionPlus.Interface.QueryOptions) | Options for [ConnectionPlus.query](../wiki/ConnectionPlus.Class.ConnectionPlus#query) and [ConnectionPlus.queryRows](../wiki/ConnectionPlus.Class.ConnectionPlus#queryrows). |
| [QueryScalarOptions](../wiki/ConnectionPlus.Interface.QueryScalarOptions) | Options for [ConnectionPlus.queryScalar](../wiki/ConnectionPlus.Class.ConnectionPlus#queryscalar). |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [CommonRequestOptions](../wiki/ConnectionPlus.TypeAlias.CommonRequestOptions) | Options for the request methods of [ConnectionPlus](../wiki/ConnectionPlus.Class.ConnectionPlus), including the SQL parameters. |
| [ExportQueryOptions](../wiki/ConnectionPlus.TypeAlias.ExportQueryOptions) | Options for [ConnectionPlus.exportQuery](../wiki/ConnectionPlus.Class.ConnectionPlus#exportquery). |
| [QueryIteratorOptions](../wiki/ConnectionPlus.TypeAlias.QueryIteratorOptions) | Options for [ConnectionPlus.queryIterator](../wiki/ConnectionPlus.Class.ConnectionPlus#queryiterator). |
