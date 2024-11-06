# date

## date:shms

Converts the number of seconds to a human-readable strings of hours,
minutes, and seconds.

If the optional argument is provided, it will be used as the format
string as 5m 50s

If you pass a negative number of seconds, the result will begin from 24
hours and subtract the seconds instead of adding from 00:00:00, giving
you a result relative to the end of the day.

Ripped off from https://github.com/Mudlet/Mudlet/blob/development/src/mudlet-lua/lua/Other.lua
But doesn't force colours into the output.


```lua
date:shms(seconds, as_string)
```

**Parameters**

- `seconds` (`number`) - The number of seconds to convert.

- `as_string` (`boolean|nil`) - Whether to return a string instead of three separate values. (Optional. Default is false.)


**Returns**

`string,string,string|string` - If `as_string` is false or not provided, returns hours, minutes, and seconds as strings, otherwise returns a single formatted string.

**Examples**

```lua
date:shms(350)
-- "00"
-- "05"
-- "50"
```

```lua
date:shms(350, true)
-- "5m 50s"
```

