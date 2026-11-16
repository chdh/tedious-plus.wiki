[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / genParamNameList

# Function: genParamNameList()

```ts
function genParamNameList(n): string;
```

Defined in: [utils/TediousUtils.ts:447](https://github.com/chdh/tedious-plus/blob/ecbfca3485098133d48c01933d8cb787e7493146/src/utils/TediousUtils.ts#L447)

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
