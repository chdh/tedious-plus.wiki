[tedious-plus](../wiki/Home) / [connExt/SqlScript](../wiki/connExt.SqlScript) / SqlScriptFileOptions

# Interface: SqlScriptFileOptions

Defined in: [connExt/SqlScript.ts:58](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L58)

Options for [SqlScriptConnExt.execFile](../wiki/connExt.SqlScript.Class.SqlScriptConnExt#execfile).

## Extends

- [`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions)

## Properties

### delimiter?

```ts
delimiter?: "GO" | ";";
```

Defined in: [connExt/SqlScript.ts:31](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L31)

The delimiter mode.

- `"GO"`: The text between `GO` lines is sent as one batch, as with SSMS and `sqlcmd`.
  A script without `GO` lines is sent as a single batch.
- `";"`: Each statement terminated by `;` is sent as a separate batch, as with SQL Workbench/J.
  Variables declared with `declare` are not visible in the following statements, and procedures, functions
  and triggers cannot be created in this mode, because their bodies contain `;`. A `GO` line is not recognized.

#### Default Value

```ts
"GO"
```

#### Inherited from

[`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions).[`delimiter`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions#delimiter)

***

### encoding?

```ts
encoding?: string;
```

Defined in: [connExt/SqlScript.ts:67](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L67)

The encoding of the script file, as a WHATWG encoding label, e.g. `"windows-1252"`.
A BOM (UTF-8, UTF-16 LE or UTF-16 BE) in the file takes precedence over this option.
Note that the label `"latin1"` means `windows-1252`, unlike with Node's `Buffer`.

#### Default Value

```ts
"utf-8"
```

***

### onMessage?

```ts
onMessage?: (message) => void;
```

Defined in: [connExt/SqlScript.ts:53](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L53)

A callback for the messages of `PRINT` and of `RAISERROR` with a severity of 10 or lower,
e.g. `{onMessage: console.log}`. Without the callback, these messages are ignored.

The server buffers the output of `PRINT`, so the messages usually arrive at the end of a batch.
`RAISERROR('...', 0, 1) WITH NOWAIT` sends a message immediately.

#### Parameters

##### message

`string`

#### Returns

`void`

#### Inherited from

[`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions).[`onMessage`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions#onmessage)

***

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [Connection.ts:29](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/Connection.ts#L29)

The number of milliseconds before the request is considered failed, or 0 for no timeout.
When no timeout is set, the `options.requestTimeout` of the `Connection` is used.

#### Inherited from

[`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions).[`timeoutMs`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions#timeoutms)

***

### variables?

```ts
variables?: Record<string, unknown> | Map<string, unknown>;
```

Defined in: [connExt/SqlScript.ts:44](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/connExt/SqlScript.ts#L44)

Variables for JavaScript expressions in the script, as an object or a `Map`.

When variables are passed, expressions in the form `${...}`, as in JS template literals, are replaced by their
values, e.g. `select * from ${tableName} where id > ${minId + 1}`. An expression ends at the first `}`.
Expressions within comments are ignored. Without variables, `${` is ordinary text.

The values are inserted without SQL quoting. When a value is used within an SQL string literal
(e.g. `'${name}'`), `'` characters in the value must be doubled by the caller.
Values from untrusted sources must not be inserted, because of the risk of SQL injection.

#### Inherited from

[`SqlScriptOptions`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions).[`variables`](../wiki/connExt.SqlScript.Interface.SqlScriptOptions#variables)
