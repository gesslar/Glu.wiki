# colour

## colour:adjust_saturation

Adjusts the saturation of a colour by a given factor.

```lua
colour:adjust_saturation(rgb, factor)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `factor` (`number`) - A factor between 0 (fully desaturated) and 1 (fully saturated).


**Returns**

`table` - The adjusted RGB colour as a table with three elements: red, green, and blue.

## colour:complementary

Returns the complementary colour of a given colour.

```lua
colour:complementary(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - The complementary RGB colour as a table with three elements: red, green, and blue.

## colour:darken

Darkens a colour by a given amount.

```lua
colour:darken(rgb, amount)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to darken the colour by.


**Returns**

`table` - The darkened RGB colour as a table with three elements: red, green, and blue.

## colour:generate_triad

Generates the triad colours of a given colour.

```lua
colour:generate_triad(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - A table of RGB colours that are the triad of the given colour.

## colour:grayscale

Converts a colour to its grayscale equivalent.

```lua
colour:grayscale(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - The grayscale RGB colour as a table with three elements: red, green, and blue.

## colour:interpolate

Interpolates between two RGB colours based on a step value. Functionally,
it takes two colours and returns a third colour somewhere between the
two colours, based on the step value. Generally used to fade between two
colours. The step value is the current transition percentage as a whole
number between the two colours, with 0 being the first colour and 100 being
the second colour.
Example:
colour:interpolate({255, 0, 0}, {0, 0, 255}, 50)
Returns: {127, 0, 127}

```lua
colour:interpolate(rgb1, rgb2, step)
```

**Parameters**

- `rgb1` (`table`) - The first RGB colour as a table with three elements: red, green, and blue.

- `rgb2` (`table`) - The second RGB colour as a table with three elements: red, green, and blue.

- `step` (`number`) - The step value between 1 and 100.


**Returns**

`table` - The interpolated RGB colour as a table with three elements: red, green, and blue.

## colour:is_light

Determines if a colour is a light colour.

```lua
colour:is_light(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`boolean` - True if the colour is light, false otherwise.

## colour:lighten

Lightens a colour by a given amount.

```lua
colour:lighten(rgb, amount)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to lighten the colour by. (Optional, defaults to 30)


**Returns**

`table` - The lightened RGB colour as a table with three elements: red, green, and blue.

## colour:lighten_or_darken

Lightens or darkens the first colour by a given amount based on a comparison with the second colour.

```lua
colour:lighten_or_darken(rgb_compare, rgb_colour, amount)
```

**Parameters**

- `rgb_compare` (`table`) - The first RGB colour as a table with three elements: red, green, and blue.

- `rgb_colour` (`table`) - The second RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to lighten or darken the colour by. (Optional, defaults to 85)


**Returns**

`table` - The adjusted RGB colour as a table with three elements: red, green, and blue. Unless the colours are already constrasted, in which case the original colour is returned.

## colour:random

Generates a random RGB colour.

```lua
colour:random()
```

**Returns**

`table` - A random RGB colour as a table with three elements: red, green, and blue.

## colour:random_shade

Generates a random shade of a given colour within a range.

```lua
colour:random_shade(rgb, range)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `range` (`number`) - The range to adjust the colour by (e.g., 50 means +/- 50 for R, G, and B). (Optional, defaults to 50)


**Returns**

`table` - A random RGB colour that is a shade of the given colour.

