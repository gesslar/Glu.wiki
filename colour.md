# colour

## colour:adjust_colour

Lightens or darkens a colour by a given amount.


```lua
colour:adjust_colour(rgb, amount, lighten)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to adjust the colour by.

- `lighten` (`boolean`) - Whether to lighten (true) or darken (false) the colour.


**Returns**

`table` - The adjusted RGB colour as a table with three elements: red, green, and blue.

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

**Examples**

```lua
colour:adjust_saturation({ 35, 50, 100 }, 0.5)
-- { 48, 55, 80 }
```

## colour:complementary

Returns the complementary colour of a given colour.

```lua
colour:complementary(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - The complementary RGB colour as a table with three elements: red, green, and blue.

**Examples**

```lua
colour:complementary({ 150, 150, 150 })
-- { 105, 105, 105 }
```

## colour:darken

Darkens a colour by a given amount.



```lua
colour:darken(rgb, amount)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to darken the colour by. (Optional, defaults to 30)


**Returns**

`table` - The darkened RGB colour as a table with three elements: red, green, and blue.

**Examples**

```lua
colour:darken({100,100,100},50)
-- {50, 50, 50}
```

## colour:generate_triad

Generates the triad colours of a given colour. Does not return the
original colour, but two returned colours that are considered tritones of
the original colour.

```lua
colour:generate_triad(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - A table of RGB colours that are the triad of the given colour.

**Examples**

```lua
colour:generate_triad({ 100, 100, 100 })
-- { { 15, 204, 204 }, { 100, 204, 204 } }
```

## colour:grayscale

Converts a colour to its grayscale equivalent.

```lua
colour:grayscale(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`table` - The grayscale RGB colour as a table with three elements: red, green, and blue.

**Examples**

```lua
colour:grayscale({ 35, 50, 100 })
-- { 62, 62, 62 }
```

## colour:interpolate

Interpolates between two RGB colours based on a step value. Functionally,
it takes two colours and returns a third colour somewhere between the
two colours, based on the step value. Generally used to fade between two
colours. The step value is the current transition percentage as a whole
number between the two colours, with 0 being the first colour and 100 being
the second colour.


```lua
colour:interpolate(rgb1, rgb2, factor)
```

**Parameters**

- `rgb1` (`table`) - The first RGB colour as a table with three elements: red, green, and blue.

- `rgb2` (`table`) - The second RGB colour as a table with three elements: red, green, and blue.

- `factor` (`number`) - The step value between 0 and 1.


**Returns**

`table` - The interpolated RGB colour as a table with three elements: red, green, and blue.

**Examples**

```lua
colour:interpolate({255, 0, 0}, {0, 0, 255}, 50)
-- {127, 0, 127}
```

## colour:is_light

Determines if a colour is a light colour.


```lua
colour:is_light(rgb)
```

**Parameters**

- `rgb` (`table`) - The RGB colour as a table with three elements: red, green, and blue.


**Returns**

`boolean` - True if the colour is light, false otherwise.

**Examples**

```lua
colour:is_light({255, 255, 255})
-- true
```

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

**Examples**

```lua
colour:lighten({100,100,100},50)
-- {150, 150, 150}
```

## colour:lighten_or_darken

Lightens or darkens the first colour by a given amount based on a comparison with the second colour.
If the colours are already contrasting, the original colour is returned.



```lua
colour:lighten_or_darken(rgb_compare, rgb_colour, amount)
```

**Parameters**

- `rgb_compare` (`table`) - The first RGB colour as a table with three elements: red, green, and blue.

- `rgb_colour` (`table`) - The second RGB colour as a table with three elements: red, green, and blue.

- `amount` (`number`) - The amount to lighten or darken the colour by. (Optional, defaults to 85)


**Returns**

`table` - The adjusted RGB colour as a table with three elements: red, green, and blue. Unless the colours are already constrasted, in which case the original colour is returned.

**Examples**

```lua
colour:lighten_or_darken({100,100,100}, {255,255,255}, 50)
-- {100, 100, 100}

-- If you want to a light or dark version of the same colour, you can use this:
-- This is useful if you aren't sure what the colour is, but you want to
-- have a contrasting shade.
colour:lighten_or_darken({255,255,255}, {255,255,255}, 50)
-- {205, 205, 205}
```

## colour:random

Generates a random RGB colour.

```lua
colour:random()
```

**Returns**

`table` - A random RGB colour as a table with three elements: red, green, and blue.

**Examples**

```lua
colour:random()
-- { 123, 45, 67 }
```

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

**Examples**

```lua
colour:random_shade({ 100, 100, 100 }, 50)
-- { 150, 150, 150 }
```

