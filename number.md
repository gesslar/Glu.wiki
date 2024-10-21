  # number

## glu.number:round

```lua
glu.number:round(num, digits)
```

Parameters:

- `num`: The number to round. (Required)
- `digits`: The number of digits to round to. (Optional, defaults to 0)

Returns:

- The rounded number.

Rounds a number to a specified number of decimal places.

Example:

```lua
glu.number:round(3.14159, 2)
```

Returns:

```lua
3.14
```

Example:

```lua
glu.number:round(3.14159)
```

Returns:

```lua
3
```
