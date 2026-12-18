[tedious-plus](../wiki/Home) / [connExt/SqlScript](../wiki/connExt.SqlScript) / SqlScriptConnExt

# Class: SqlScriptConnExt

Defined in: [connExt/SqlScript.ts:74](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L74)

Functions for executing SQL scripts on a database connection.

This class is accessed via [Connection.sqlScript](../wiki/Connection.Class.Connection#sqlscript).

## Constructors

### Constructor

```ts
new SqlScriptConnExt(connection): SqlScriptConnExt;
```

Defined in: [connExt/SqlScript.ts:81](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L81)

Creates a `SqlScriptConnExt` object. Applications use [Connection.sqlScript](../wiki/Connection.Class.Connection#sqlscript) instead.

#### Parameters

##### connection

[`Connection`](../wiki/Connection.Class.Connection)

#### Returns

`SqlScriptConnExt`

## Methods

### exec()

```ts
exec(script, options?): Promise<number>;
```

Defined in: [connExt/SqlScript.ts:111](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L111)

Executes an SQL script given as a string.

The script is split into batches (see option `delimiter`), which are executed one after the other in the scope
of the session. Local temporary tables (`#tmp`) and changed settings persist from one batch to the next.
Result sets of `select` statements are discarded.

The execution stops after the first batch that fails, unlike with SSMS, which continues with the next batch.
The error message contains the line number in the script. Within a batch, many errors only terminate the current
statement, unless `XACT_ABORT` is `ON` (e.g. with the Tedious connection option `abortTransactionOnError`).

The script is not executed within a transaction. When the script fails, a transaction opened by the script
may remain open on the connection. `set xact_abort on` is recommended for scripts that use transactions.

Usage:
```js
await conn.sqlScript.exec("create table t1 (id int)\nGO\ninsert into t1 values (1)");
await conn.sqlScript.exec("select * into ${target} from t1", {variables: {target: "t2"}});
```

#### Parameters

##### script

`string`

The text of the SQL script.

##### options?

[`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions) = `{}`

Optional settings, e.g. the delimiter mode and the variables for expressions.

#### Returns

`Promise`\<`number`\>

A promise for the number of batches executed. The promise is rejected when the script fails.

***

### execFile()

```ts
execFile(path, options?): Promise<number>;
```

Defined in: [connExt/SqlScript.ts:132](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L132)

Executes an SQL script from a text file.

The notes of [SqlScriptConnExt.exec](../wiki/#exec) apply.

Usage:
```js
await conn.sqlScript.execFile("scripts/create.sql");
await conn.sqlScript.execFile("scripts/update.sql", {delimiter: ";", onMessage: console.log});
```

#### Parameters

##### path

`string`

The path of the script file.

##### options?

[`SqlScriptFileOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptFileOptions) = `{}`

Optional settings, e.g. the delimiter mode, the variables for expressions and the encoding of the file.

#### Returns

`Promise`\<`number`\>

A promise for the number of batches executed. The promise is rejected when the script fails.
