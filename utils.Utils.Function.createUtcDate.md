[tedious-plus](../wiki/Home) / [utils/Utils](../wiki/utils.Utils) / createUtcDate

# Function: createUtcDate()

```ts
function createUtcDate(
   year, 
   month, 
   day, 
   hour?, 
   minute?, 
   second?
): Date;
```

Defined in: [utils/Utils.ts:98](https://github.com/chdh/tedious-plus/blob/7d42db989cec2b6571de7a44029a93b67ce6f6b5/src/utils/Utils.ts#L98)

Creates an UTC date value which can be used for SQL server.

Note that month values are from 1 to 12 here!

## Parameters

### year

`number`

### month

`number`

### day

`number`

### hour?

`number` = `0`

### minute?

`number` = `0`

### second?

`number` = `0`

## Returns

`Date`
