[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / genParamNameList

# Function: genParamNameList()

```ts
function genParamNameList(n): string;
```

Defined in: [utils/TediousUtils.ts:447](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L447)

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
