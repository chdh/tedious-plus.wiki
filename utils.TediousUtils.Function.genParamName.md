[tedious-plus](../wiki/Home) / [utils/TediousUtils](../wiki/utils.TediousUtils) / genParamName

# Function: genParamName()

```ts
function genParamName(paramNo): string;
```

Defined in: [utils/TediousUtils.ts:424](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/TediousUtils.ts#L424)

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
