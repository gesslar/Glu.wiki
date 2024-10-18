# date

## glu.date.shms

```lua
glu.date.shms(seconds, as_string)
```

Parameters:

- `seconds`: The number of seconds to convert. (Required)
- `as_string`: Whether to return a string instead of three separate values. (Optional, defaults to false)

Returns:

- If `as_string` is false or not provided, returns hours, minutes, and seconds as strings.
- If `as_string` is true, returns a single formatted string.

Converts the number of seconds to a human-readable string of hours, minutes, and seconds. For example, 350 seconds is "05:50". If the optional argument is provided, it will be used as the format string as "5m 50s".

Example:

```lua
glu.date.shms(350, true)
```

Returns:

```lua
"0h 5m 50s"
```

Example:

```lua
glu.date.shms(350)
```

Returns:

```lua
"00", "05", "50"
```
