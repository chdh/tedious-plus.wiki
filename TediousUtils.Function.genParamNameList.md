[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / genParamNameList

# Function: genParamNameList()

```ts
function genParamNameList(n): string;
```

Defined in: [TediousUtils.ts:424](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L424)

Returns a string with automatically generated parameter names in the form "@a,@b,@c,...".

Usage, together with the `paramValues` option:
```js
const values = [123, "abc", true];
await conn.execSql(`insert into t1 values (${genParamNameList(values.length)})`, {paramValues: values});
```

## Parameters

### n

`number`

The number of parameter names.

## Returns

`string`
