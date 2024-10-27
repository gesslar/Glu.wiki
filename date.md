# date

## date:shms

Converts the number of seconds to a human-readable strings of hours, minutes, and seconds.
For example: 350 seconds is "05:50"
If the optional argument is provided, it will be used as the format string
as 5m 50s
Ripped off from https://github.com/Mudlet/Mudlet/blob/development/src/mudlet-lua/lua/Other.lua
But doesn't force colours into the output.
@type function
@overload fun(seconds: number, as_string: boolean|nil): string

```lua
date:shms(seconds, as_string)
```

**Parameters**

- `seconds` (`number`) - The number of seconds to convert.

- `as_string` (`boolean|nil`) - Whether to return a string instead of three separate values. (Optional. Default is false.)


**Returns**

`string` - If `as_string` is true, returns a single formatted string.

