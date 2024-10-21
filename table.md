# table

## glu.table:map

```lua
glu.table:map(t, fn, ...)
```

Parameters:

- `t`: The table to map over. (Required)
- `fn`: The function to apply to each element of the table. (Required)
- `...`: Additional arguments to pass to the function. (Optional)

Returns:

- A new table with the function applied to each element.

Applies a function to each element of a table and returns a new table with the results.

Example:

```lua
glu.table:map({1, 2, 3}, function(k, v) return v * 2 end)
```

Returns:

```lua
{2, 4, 6}
```

## glu.table:values

```lua
glu.table:values(t)
```

Parameters:

- `t`: The table to get the values from. (Required)

Returns:

- A new table with the values of the original table.

Returns a new table containing only the values from the given table.

Example:

```lua
glu.table:values({a = 1, b = 2, c = 3})
```

Returns:

```lua
{1, 2, 3}
```

## glu.table:uniform_type

```lua
glu.table:uniform_type(t, typ)
```

Parameters:

- `t`: The table to check. (Required)
- `typ`: The type to check for. (Required)

Returns:

- `true` if all elements in the table are of the specified type, otherwise `false`.
