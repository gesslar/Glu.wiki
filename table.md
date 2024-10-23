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

## glu.table:distinct

```lua
glu.table:distinct(t)
```

Parameters:

- `t`: The table to get the distinct elements from. (Required)

Returns:

- A new table with the distinct elements of the original table.

Example:

```lua
glu.table:distinct({1, 2, 2, 3, 4, 4})
```

Returns:

```lua
{1, 2, 3, 4}
```

## glu.table:pop

```lua
glu.table:pop(t)
```

Parameters:

- `t`: The table to pop the last element from. (Required)

Returns:

- The last element of the table.

Example:

```lua
local lastElement = glu.table:pop({1, 2, 3})
```

Returns:

```lua
3
```

## glu.table:push

```lua
glu.table:push(t, v)
```

Parameters:

- `t`: The table to push the element to. (Required)
- `v`: The element to push to the table. (Required)

Returns:

- The new length of the table.

Example:

```lua
local newLength = glu.table:push({1, 2}, 3)
```

Returns:

```lua
3
```

## glu.table:unshift

```lua
glu.table:unshift(t, v)
```

Parameters:

- `t`: The table to unshift the element to. (Required)
- `v`: The element to unshift to the table. (Required)

Returns:

- The new length of the table.

Example:

```lua
local newLength = glu.table:unshift({2, 3}, 1)
```

Returns:

```lua
3
```

## glu.table:shift

```lua
glu.table:shift(t)
```

Parameters:

- `t`: The table to shift the first element from. (Required)

Returns:

- The first element of the table.

Example:

```lua
local firstElement = glu.table:shift({1, 2, 3})
```

Returns:

```lua
1
```

## glu.table:allocate

```lua
glu.table:allocate(source, spec)
```

Parameters:

- `source`: The source table to allocate from. (Required)
- `spec`: The spec to allocate the new table with. (Required)

Returns:

- A new table allocated from the source and spec.

Example:

```lua
local allocatedTable = glu.table:allocate({1, 2, 3}, {4, 5, 6})
```

Returns:

```lua
{1 = 4, 2 = 5, 3 = 6}
```

## glu.table:is_indexed

```lua
glu.table:is_indexed(t)
```

Parameters:

- `t`: The table to check. (Required)

Returns:

- `true` if the table is indexed, `false` otherwise.

Example:

```lua
local isIndexed = glu.table:is_indexed({1, 2, 3})
```

Returns:

```lua
true
```

## glu.table:is_associative

```lua
glu.table:is_associative(t)
```

Parameters:

- `t`: The table to check. (Required)

Returns:

- `true` if the table is associative, `false` otherwise.

Example:

```lua
local isAssociative = glu.table:is_associative({a = 1, b = 2})
```

Returns:

```lua
true
```
