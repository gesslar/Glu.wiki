# NumberClass

## number.average

Calculates the average of a list of numbers. The input can be a single
table of numbers or multiple numbers as individual arguments.

**Parameters**

- `...` (`number|number[]`) - The numbers to average.

**Returns**

`number` - The average of the numbers.

## number.clamp

Clamps a number between a minimum and maximum value.

**Parameters**

- `num` (`number`) - The number to clamp.
- `min` (`number`) - The minimum value.
- `max` (`number`) - The maximum value.

**Returns**

`number` - The clamped number.

## number.constrain

Constrains a number to a certain precision.

**Parameters**

- `num` (`number`) - The number to constrain.
- `precision` (`number`) - The precision (e.g., 0.1, 0.01, etc.).

**Returns**

`number` - The constrained number.

## number.is_approximate

Checks if two numbers are approximately equal, given a percentage tolerance.

**Parameters**

- `a` (`number`) - The first number.
- `b` (`number`) - The second number.
- `percent_tolerance` (`number`) - The percentage tolerance.

**Returns**

`boolean` - Whether the numbers are approximately equal.

## number.is_between

Checks if a number is between a minimum and maximum value.

**Parameters**

- `num` (`number`) - The number to check.
- `min` (`number`) - The minimum value.
- `max` (`number`) - The maximum value.

**Returns**

`boolean` - Whether the number is between the minimum and maximum values.

## number.lerp

Linearly interpolates between two values.

**Parameters**

- `a` (`number`) - The starting value.
- `b` (`number`) - The ending value.
- `t` (`number`) - The interpolation factor.

**Returns**

`number` - The interpolated value.

## number.lerp_ease_in

Linearly interpolates between two values, easing in at the beginning.

**Parameters**

- `start` (`number`) - The starting value.
- `end_val` (`number`) - The ending value.
- `t` (`number`) - The interpolation factor.

**Returns**

`number` - The interpolated value.

## number.lerp_ease_out

Linearly interpolates between two values, easing out at the end.

**Parameters**

- `start` (`number`) - The starting value.
- `end_val` (`number`) - The ending value.
- `t` (`number`) - The interpolation factor.

**Returns**

`number` - The interpolated value.

## number.lerp_smooth

Linearly interpolates between two values, smoothly easing in and out.

**Parameters**

- `start` (`number`) - The starting value.
- `end_val` (`number`) - The ending value.
- `t` (`number`) - The interpolation factor.

**Returns**

`number` - The interpolated value.

## number.lerp_smoother

Linearly interpolates between two values, smoothly easing in and out.

**Parameters**

- `start` (`number`) - The starting value.
- `end_val` (`number`) - The ending value.
- `t` (`number`) - The interpolation factor.

**Returns**

`number` - The interpolated value.

## number.map

Maps a value from one range to another. The input value is scaled to the
output range.

**Parameters**

- `value` (`number`) - The value to map.
- `in_min` (`number`) - The minimum value of the input range.
- `in_max` (`number`) - The maximum value of the input range.
- `out_min` (`number`) - The minimum value of the output range.
- `out_max` (`number`) - The maximum value of the output range.

**Returns**

`number` - The mapped value.

## number.max

Returns the maximum value from a list of numbers. The input can be a single
table of numbers or multiple numbers as individual arguments.

**Parameters**

- `...` (`number|number[]`) - The numbers to compare.

**Returns**

`number` - The maximum value.

## number.min

Returns the minimum value from a list of numbers. The input can be a single
table of numbers or multiple numbers as individual arguments.

**Parameters**

- `...` (`number|number[]`) - The numbers to compare.

**Returns**

`number` - The minimum value.

## number.normalize

Normalizes a number to a range between 0 and 1.

**Parameters**

- `num` (`number`) - The number to normalize.
- `min` (`number`) - The minimum value of the range.
- `max` (`number`) - The maximum value of the range.

**Returns**

`number` - The normalized number.

## number.percent

Returns the value of a percentage relative to a total.

**Parameters**

- `percent` (`number`) - The percentage
- `total` (`number`) - The total value.
- `round_digits` (`number?`) - The number of digits to round the result to.

**Returns**

`number` - The value of the percentage relative to the total.

**Examples**

```lua
number.percent(5, 20)
-- 1
```

## number.percent_of

Calculates the percentage of the first value relative to the second value.

**Parameters**

- `numerator` (`number`) - The numerator of the percentage.
- `denominator` (`number`) - The denominator of the percentage.
- `round_digits` (`number?`) - The number of digits to round the result to.

**Returns**

`number` - The percentage of the numerator relative to the denominator.

**Examples**

```lua
number.percent_of(5, 20)
-- 5
```

## number.positive

Checks if a number is positive.

**Parameters**

- `num` (`number`) - The number to check.

**Returns**

`boolean` - Whether the number is positive.

## number.random_clamp

Returns a random number between a minimum and maximum value.

**Parameters**

- `min` (`number`) - The minimum value.
- `max` (`number`) - The maximum value.

**Returns**

`number` - A random number between the minimum and maximum values.

**Examples**

```lua
number.random_clamp(1, 10)
-- 5
```

## number.round

Rounds a number to a certain precision.

**Parameters**

- `num` (`number`) - The number to round.
- `digits` (`number?`) - The number of digits to round to.

**Returns**

`number` - The rounded number.

## number.sum

Sums a list of numbers. The input can be a single table of numbers or
multiple numbers as individual arguments.

**Parameters**

- `...` (`number|number[]`) - The numbers to sum.

**Returns**

`number` - The sum of the numbers.

