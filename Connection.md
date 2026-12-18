[tedious-plus](../wiki/Home) / Connection

# Connection

This module provides an enhanced `Connection` for communicating with the database server.

## Classes

| Class | Description |
| ------ | ------ |
| [Connection](../wiki/Connection.Class.Connection) | A wrapper class for the Tedious `Connection` class. |

## Interfaces

| Interface | Description |
| ------ | ------ |
| [BasicRequestOptions](../wiki/Connection.Interface.BasicRequestOptions) | Options that are common to all request methods of [Connection](../wiki/Connection.Class.Connection). |
| [QueryOptions](../wiki/Connection.Interface.QueryOptions) | Options for [Connection.query](../wiki/Connection.Class.Connection#query) and [Connection.queryRows](../wiki/Connection.Class.Connection#queryrows). |
| [QueryScalarOptions](../wiki/Connection.Interface.QueryScalarOptions) | Options for [Connection.queryScalar](../wiki/Connection.Class.Connection#queryscalar). |

## Type Aliases

| Type Alias | Description |
| ------ | ------ |
| [BulkLoadOptions](../wiki/Connection.TypeAlias.BulkLoadOptions) | Options for [Connection.bulkLoad](../wiki/Connection.Class.Connection#bulkload). |
| [CommonRequestOptions](../wiki/Connection.TypeAlias.CommonRequestOptions) | Options for the request methods of [Connection](../wiki/Connection.Class.Connection), including the SQL parameters. |
| [QueryIteratorOptions](../wiki/Connection.TypeAlias.QueryIteratorOptions) | Options for [Connection.queryIterator](../wiki/Connection.Class.Connection#queryiterator). |
