[tedious-plus](../wiki/Home) / [AsyncRowIterator](../wiki/AsyncRowIterator) / AsyncRowIteratorOptions

# Interface: AsyncRowIteratorOptions\<RT\>

Defined in: [AsyncRowIterator.ts:17](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/AsyncRowIterator.ts#L17)

Options for the [AsyncRowIterator](../wiki/AsyncRowIterator.Class.AsyncRowIterator) constructor.

## Type Parameters

### RT

`RT` *extends* [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType) = [`RowType`](../wiki/utils.TediousUtils.TypeAlias.RowType)

## Properties

### fifoSize?

```ts
fifoSize?: number;
```

Defined in: [AsyncRowIterator.ts:28](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/AsyncRowIterator.ts#L28)

The target size for the internal row buffer FIFO.

Rows received from the server are stored in this FIFO until they are delivered by the iterator.
When the FIFO reaches this size, the request is paused. It is resumed when the number of buffered
rows has dropped to half of this size.

#### Default Value

```ts
1024
```

***

### rowType?

```ts
rowType?: RT;
```

Defined in: [AsyncRowIterator.ts:35](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/AsyncRowIterator.ts#L35)

The format of the rows delivered by the iterator.

#### Default Value

```ts
"ObjectRow"
```
