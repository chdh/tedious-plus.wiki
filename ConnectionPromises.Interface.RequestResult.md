[tedious-plus](../wiki/Home) / [ConnectionPromises](../wiki/ConnectionPromises) / RequestResult

# Interface: RequestResult

Defined in: [ConnectionPromises.ts:88](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L88)

The result from executing an SQL request.

## Properties

### metadata

```ts
metadata: RowMetadata;
```

Defined in: [ConnectionPromises.ts:104](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L104)

Column metadata of the result set.

***

### rowCount

```ts
rowCount: number;
```

Defined in: [ConnectionPromises.ts:93](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L93)

The number of rows affected or returned.

***

### rows

```ts
rows: RowValues[];
```

Defined in: [ConnectionPromises.ts:99](https://github.com/chdh/tedious-plus/blob/66843df1015dba4706d93f0d43653735beb81f47/src/ConnectionPromises.ts#L99)

The rows returned by the query.
Only the first result set is processed. Extra result sets are ignored.
