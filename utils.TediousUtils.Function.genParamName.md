[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / genParamName

# Function: genParamName()

```ts
function genParamName(paramNo): string;
```

Defined in: [utils/TediousUtils.ts:424](https://github.com/chdh/tedious-plus/blob/dbc678de4c52c9f624134e03f375ea40fcd1c964/src/utils/TediousUtils.ts#L424)

Generates an automatic parameter name.

Parameter names are generated in the following sequence:<br>
'a' - 'z', 'aa' - 'az', 'ba' - 'bz', ... 'za' - 'zz', 'aaa' ...

For use in an SQL statement, the "@" character must be added as a prefix.

## Parameters

### paramNo

`number`

The zero-based parameter number.

## Returns

`string`
