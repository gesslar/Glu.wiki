# number

## number.clamp

Clamps a number within a range.

```lua
number.clamp(num, min, max)
```

**Parameters**

- `num` (`number`) - The number to clamp.

- `min` (`number`) - The minimum allowed value.

- `max` (`number`) - The maximum allowed value.


**Returns**

`number` - The clamped number.

**Examples**

```lua
number.clamp(10, 1, 100)
-- 10
```

## number.is_approximate

Checks if two numbers are approximately equal within a percentage tolerance.

```lua
number.is_approximate(a, b, percent_tolerance)
```

**Parameters**

- `a` (`number`) - The first number.

- `b` (`number`) - The second number.

- `percent_tolerance` (`number`) - The percentage allowed difference (default is 5%).


**Returns**

`boolean` - True if the numbers are approximately equal, false otherwise.

**Examples**

```lua
number.is_approximate(10, 11, 10)
-- true
```

## number.lerp

Linearly interpolates between two numbers.

```lua
number.lerp(a, b, t)
```

**Parameters**

- `a` (`number`) - The starting value.

- `b` (`number`) - The ending value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The interpolated value.

**Examples**

```lua
number.lerp(0, 100, 0.5)
-- 50
```

## number.lerp_ease_in

Eases a number in towards a target value.

```lua
number.lerp_ease_in(start, end_val, t)
```

**Parameters**

- `start` (`number`) - The starting value.

- `end_val` (`number`) - The target value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The eased value.

**Examples**

```lua

## number.lerp_ease_out

Eases a number out towards a target value.

```lua
number.lerp_ease_out(start, end_val, t)
```

**Parameters**

- `start` (`number`) - The starting value.

- `end_val` (`number`) - The target value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The eased value.

**Examples**

```lua

## number.lerp_smooth

Smoothly interpolates between two numbers using a cubic function.

```lua
number.lerp_smooth(start, end_val, t)
```

**Parameters**

- `start` (`number`) - The starting value.

- `end_val` (`number`) - The ending value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The interpolated value.

**Examples**

```lua
number.lerp_smooth(0, 100, 0.5)
-- 50
```

## number.lerp_smoother

Smoothly interpolates between two numbers using a quintic function.

```lua
number.lerp_smoother(start, end_val, t)
```

**Parameters**

- `start` (`number`) - The starting value.

- `end_val` (`number`) - The ending value.

- `t` (`number`) - The interpolation factor (between 0 and 1).


**Returns**

`number` - The interpolated value.

**Examples**

```lua

## number.map

Maps a number from one range to another.

```lua
number.map(value, in_min, in_max, out_min, out_max)
```

**Parameters**

- `value` (`number`) - The input number.

- `in_min` (`number`) - The minimum of the input range.

- `in_max` (`number`) - The maximum of the input range.

- `out_min` (`number`) - The minimum of the output range.

- `out_max` (`number`) - The maximum of the output range.


**Returns**

`number` - The mapped number.

**Examples**

```lua
number.map(50, 0, 100, 0, 100)
-- 50
```

## number.max

Returns the maximum value in a list of numbers or a table.
@param ... number|number[] - Either a list of numbers or a single table of numbers.

```lua
number.max()
```

**Returns**

`number` - The maximum value.

**Examples**

```lua
number.max(1, 2, 3)
-- 3
```

## number.min

Returns the minimum value in a list of numbers or a table.
@param ... number|table[] - Either a list of numbers or a single table of numbers.

```lua
number.min()
```

**Returns**

`number` - The minimum value.

**Examples**

```lua
number.min(1, 2, 3)
-- 1
```

## number.round

Rounds a number to a specified number of decimal places.


```lua
number.round(num, digits)
```

**Parameters**

- `num` (`number`) - The number to round.

- `digits` (`number`) - The number of digits to round to. (Optional. Default is 0.)


**Returns**

`number` - The rounded number.

**Examples**

```lua
number.round(3.14159, 2)
-- 3.14
```

## number.sign

Returns the sign of a number.

```lua
number.sign(num)
```

**Parameters**

- `num` (`number`) - The number to check.


**Returns**

`number` - -1 if num is negative, 1 if positive, and 0 if zero.

**Examples**

```lua
number.sign(10)
-- 1
```

## number.sum

Sums a list of numbers.
@param ... number[] - The numbers to sum.

```lua
number.sum()
```

**Returns**

`number` - The sum of the numbers.

**Examples**

```lua
number.sum(1, 2, 3)
-- 6
```

