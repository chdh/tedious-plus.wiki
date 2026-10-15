[tedious-plus](../wiki/Home) / ConnectionPromises

# ConnectionPromises

Promisified wrappers for the methods of the Tedious `Connection` class.

## Interfaces

| Interface | Description |
| ------ | ------ |
| [RequestResult](../wiki/ConnectionPromises.Interface.RequestResult) | The result from executing an SQL request. |

## Functions

| Function | Description |
| ------ | ------ |
| [close](../wiki/ConnectionPromises.Function.close) | Closes a connection. |
| [connect](../wiki/ConnectionPromises.Function.connect) | Opens a connection to the database server. |
| [execSql](../wiki/ConnectionPromises.Function.execSql) | Executes an SQL query and returns the result. |
| [execSqlBatch](../wiki/ConnectionPromises.Function.execSqlBatch) | Executes an SQL batch block. |
| [execSqlIterator](../wiki/ConnectionPromises.Function.execSqlIterator) | Executes an SQL query and returns an `AsyncRowIterator` to process the result set. |
