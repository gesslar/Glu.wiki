# number

## number:clamp

Clamps a number within a range.

```lua
number:clamp(num, min, max)
```

**Parameters**

- `num` (`number`) - The number to clamp.

- `min` (`number`) - The minimum allowed value.

- `max` (`number`) - The maximum allowed value.


**Returns**

`number` - The clamped number.

## number:is_approximate

Checks if two numbers are approximately equal within a percentage tolerance.

```lua
number:is_approximate(a, b, percent_tolerance)
```

**Parameters**

- `a` (`number`) - The first number.

- `b` (`number`) - The second number.

- `percent_tolerance` (`number`) - The percentage allowed difference (default is 5%).


**Returns**

`boolean` - True if the numbers are approximately equal, false otherwise.

## number:lerp

Linearly interpolates between two numbers.

```lua
number:lerp(a, b, t)
```

**Parameters**

- `a` (`number`) - The starting value.

- `b` (`number`) - The ending value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The interpolated value.

## number:map

Maps a number from one range to another.

```lua
number:map(value, in_min, in_max, out_min, out_max)
```

**Parameters**

- `value` (`number`) - The input number.

- `in_min` (`number`) - The minimum of the input range.

- `in_max` (`number`) - The maximum of the input range.

- `out_min` (`number`) - The minimum of the output range.

- `out_max` (`number`) - The maximum of the output range.


**Returns**

`number` - The mapped number.

## number:max

Returns the maximum value in a list of numbers or a table.
@param ... number|number[] - Either a list of numbers or a single table of numbers.

```lua
number:max()
```

**Returns**

`number` - The maximum value.

## number:min

Returns the minimum value in a list of numbers or a table.
@param ... number|table[] - Either a list of numbers or a single table of numbers.

```lua
number:min()
```

**Returns**

`number` - The minimum value.

## number:round

Rounds a number to a specified number of decimal places.


```lua
number:round(num, digits)
```

**Parameters**

- `num` (`number`) - The number to round.

- `digits` (`number`) - The number of digits to round to. (Optional. Default is 0.)


**Returns**

`number` - The rounded number.

**Examples**

```lua
number:round(3.14159, 2)
-- 3.14
```

## number:sign

Returns the sign of a number.

```lua
number:sign(num)
```

**Parameters**

- `num` (`number`) - The number to check.


**Returns**

`number` - -1 if num is negative, 1 if positive, and 0 if zero.

