[tedious-plus](../wiki/Home) / [TediousUtils](../wiki/TediousUtils) / genParamName

# Function: genParamName()

```ts
function genParamName(paramNo): string;
```

Defined in: [TediousUtils.ts:401](https://github.com/chdh/tedious-plus/blob/78b71b57d8a08137e0b312dc0c28f57329205fc5/src/TediousUtils.ts#L401)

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
