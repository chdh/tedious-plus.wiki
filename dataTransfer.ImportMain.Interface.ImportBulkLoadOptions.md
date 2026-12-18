[tedious-plus](../wiki/Home) / [dataTransfer/ImportMain](../wiki/dataTransfer.ImportMain) / ImportBulkLoadOptions

# Interface: ImportBulkLoadOptions

Defined in: [dataTransfer/ImportMain.ts:84](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L84)

Options for the bulk load, which is used to insert the rows.

## Properties

### checkConstraints?

```ts
checkConstraints?: boolean;
```

Defined in: [dataTransfer/ImportMain.ts:99](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L99)

`true` to check the constraints of the table (T-SQL `CHECK_CONSTRAINTS`).

#### Default Value

```ts
true
```

***

### fireTriggers?

```ts
fireTriggers?: boolean;
```

Defined in: [dataTransfer/ImportMain.ts:106](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L106)

`true` to fire the insert triggers of the table (T-SQL `FIRE_TRIGGERS`).

#### Default Value

```ts
false
```

***

### keepNulls?

```ts
keepNulls?: boolean;
```

Defined in: [dataTransfer/ImportMain.ts:113](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L113)

`true` to keep `NULL` values, `false` to replace them by the default values of the columns (T-SQL `KEEP_NULLS`).

#### Default Value

```ts
true
```

***

### lockTable?

```ts
lockTable?: boolean;
```

Defined in: [dataTransfer/ImportMain.ts:120](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L120)

`true` to lock the table with a bulk update (BU) lock during the import, which makes the import faster (T-SQL `TABLOCK`).

#### Default Value

```ts
true
```

***

### order?

```ts
order?: Record<string, "ASC" | "DESC">;
```

Defined in: [dataTransfer/ImportMain.ts:126](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L126)

The order of the rows in the input file, e.g. `{id: "ASC"}`. When it matches the clustered index of the table,
the server can skip sorting the rows (T-SQL `ORDER`).

***

### timeoutMs?

```ts
timeoutMs?: number;
```

Defined in: [dataTransfer/ImportMain.ts:92](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/dataTransfer/ImportMain.ts#L92)

The number of milliseconds before the import is considered failed, or 0 for no timeout.
The timeout applies to the whole import, because the server responds only after all rows have been sent.

#### Default Value

```ts
3600000 (1 hour)
```
