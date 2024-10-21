# colour

## glu.colour:complementary

```lua
glu.colour:complementary(rgb)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.

Returns:

- The complementary colour as a table with three elements: red, green, and blue.

Returns the complementary colour of an RGB colour.

Example:

```lua
glu.colour:complementary({255, 0, 0})
```

Returns:

```lua
{0, 255, 255}
```

## glu.colour:darken

```lua
glu.colour:darken(rgb, amount)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.
- `amount`: The amount to darken the colour by. (Optional, defaults to 30)

Returns:

- The darkened colour as a table with three elements: red, green, and blue.

Darkens an RGB colour by a given amount.

Example:

```lua
glu.colour:darken({255, 255, 255}, 50)
```

Returns:

```lua
{255, 204, 204}
```

## glu.colour:interpolate

```lua
glu.colour:interpolate(rgb1, rgb2, step)
```

Parameters:

- `rgb1`: The first RGB colour as a table with three elements: red, green, and blue.
- `rgb2`: The second RGB colour as a table with three elements: red, green, and blue.
- `step`: The current transition percentage as a whole number between the two colours, with 0 being the first colour and 100 being the second colour.

Returns:

- The interpolated colour as a table with three elements: red, green, and blue.

Interpolates between two RGB colours based on a step value. Functionally,
it takes two colours and returns a third colour somewhere between the
two colours, based on the step value. Generally used to fade between two
colours. The step value is the current transition percentage as a whole
number between the two colours, with 0 being the first colour and 100 being
the second colour.

Example:

```lua
glu.colour:interpolate({255, 0, 0}, {0, 0, 255}, 50)
```

Returns:

```lua
{127, 0, 127}
```

## glu.colour:is_light

```lua
glu.colour:is_light(rgb)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.

Returns:

- `true` if the colour is light, `false` otherwise.

Determines if a colour is a light colour.

Example:

```lua
glu.colour:is_light({255, 255, 255})
```

Returns:

```lua
true
```

## glu.colour:lighten

```lua
glu.colour:lighten(rgb, amount)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.
- `amount`: The amount to lighten the colour by. (Optional, defaults to 30)

Returns:

- The lightened colour as a table with three elements: red, green, and blue.

Lightens an RGB colour by a given amount.

Example:

```lua
glu.colour:lighten({255, 0, 0}, 50)
```

Returns:

```lua
{255, 50, 50}
```

## glu.colour:lighten_or_darken

```lua
glu.colour:lighten_or_darken(rgb_colour, rgb_compare, amount)
```

Parameters:

- `rgb_colour`: The RGB colour as a table with three elements: red, green, and blue.
- `rgb_compare`: The RGB colour to compare to as a table with three elements: red, green, and blue.
- `amount`: The amount to lighten or darken the colour by. (Optional, defaults to 85)

Returns:

- The adjusted RGB colour as a table with three elements: red, green, and blue.

Adjusts an RGB colour to be lighter or darker based on the lightness of
another colour.

Example:

```lua
glu.colour:lighten_or_darken({255, 0, 0}, {0, 0, 255}, 50)
```

Returns:

```lua
{255, 50, 50}
```

## glu.colour:grayscale

```lua
glu.colour:grayscale(rgb)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.

Returns:

- The grayscale colour as a table with three elements: red, green, and blue.

Converts an RGB colour to its grayscale equivalent.

Example:

```lua
glu.colour:grayscale({255, 255, 255})
```

Returns:

```lua
{255, 255, 255}
```

## glu.colour:adjust_saturation

```lua
glu.colour:adjust_saturation(rgb, factor)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.
- `factor`: A factor between 0 (fully desaturated) and 1 (fully saturated).

Returns:

- The adjusted RGB colour as a table with three elements: red, green, and blue.

Adjusts the saturation of an RGB colour by a given factor.

Example:

```lua
glu.colour:adjust_saturation({255, 255, 255}, 0.5)
```

Returns:

```lua
{255, 255, 255}
```

## glu.colour:random

```lua
glu.colour:random()
```

Returns:

- The random RGB colour as a table with three elements: red, green, and blue.

Generates a random RGB colour.

Example:

```lua
glu.colour:random()
```

Returns:

```lua
{255, 255, 255}
```

## glu.colour:random_shade

```lua
glu.colour:random_shade(rgb, range)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.
- `range`: The range to adjust the colour by (e.g., 50 means +/- 50 for R, G, and B). (Optional, defaults to 50)

Returns:

- The random shade of the given colour as a table with three elements: red, green, and blue.

Generates a random shade of a given colour within a range.

Example:

```lua
glu.colour:random_shade({255, 255, 255}, 50)
```

Returns:

```lua
{255, 255, 255}
```

## glu.colour:generate_triad

```lua
glu.colour:generate_triad(rgb)
```

Parameters:

- `rgb`: The RGB colour as a table with three elements: red, green, and blue.

Returns:

- The triad colours of the given colour as a table with three elements: red, green, and blue.

Generates the triad colours of a given colour.

Example:

```lua
glu.colour:generate_triad({46,36,232})
```

Returns:

```lua
{
  { 216, 204, 204 },
  { 46, 204, 204 }
}
```
