# table

## table:allocate

Allocates a new table based on the source and spec. Essentially, it
combines the spec, which can be an indexed table, a function, or a single
value, with the source, which must be an indexed table.

- If the spec is a table, it must have the same number of elements as the
  source and each element will be mapped to the corresponding element in
  the source.
- If the spec is a function, it will be applied to each element of the
  source.
- Otherwise, if the spec is only a single value, it will be applied to
  every element in the source.


```lua
table:allocate(source, spec)
```

**Parameters**

- `source` (`table`) - The source table to allocate from.

- `spec` (`table|function|any`) - The spec to allocate the new table with.


**Returns**

`table` - A new table allocated from the source and spec.

**Examples**

```lua
table:allocate({"a", "b", "c"}, "x")
-- {a = "x", b = "x", c = "x"}
```
```lua
table:allocate({"a","b","c"}, {1, 2, 3})
-- {a = 1, b = 2, c = 3}
```
```lua
table:allocate({ "a", "b", "c" }, function(k, v)
  return string.byte(v)
end)
-- {a = 97, b = 98, c = 99}
```

## table:distinct

Takes a table and returns a new table with the distinct elements of the original table.

```lua
table:distinct(t)
```

**Parameters**

- `t` (`table`) - The table to get the distinct elements from.


**Returns**

`table` - A new table with the distinct elements of the original table.

**Examples**

```lua
table:distinct({1, 2, 2, 3, 4, 4, 5})
-- {1, 2, 3, 4, 5}
```

## table:is_associative

Checks if a table is associative (has non-integer keys).

Returns true if the table is associative (has non-integer keys).


```lua
table:is_associative(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is associative, false otherwise.

**Examples**

```lua
table:is_associative({a = 1, b = 2, c = 3})
-- true
```

## table:is_indexed

Checks if a table is indexed (like an array).

Returns true if the table is indexed (like an array).


```lua
table:is_indexed(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is indexed, false otherwise.

**Examples**

```lua
table:is_indexed({1, 2, 3})
-- true
```

## table:map

Takes a table and a function and returns a new table with the function
applied to each element of the original table.

@param ... any - Additional arguments to pass to the function.

```lua
table:map(t, fn)
```

**Parameters**

- `t` (`table`) - The table to map over.

- `fn` (`function`) - The function to apply to each element of the table.


**Returns**

`table` - A new table with the function applied to each element.

**Examples**

```lua
table:map({1, 2, 3}, function(k, v) return v * 2 end)
-- {2, 4, 6}
```

## table:pop

Removes and returns the last element of a table.

```lua
table:pop(t)
```

**Parameters**

- `t` (`table`) - The table to pop the last element from.


**Returns**

`any` - The last element of the table.

**Examples**

```lua
table:pop({1, 2, 3})
-- 3
```

## table:push

Adds an element to the end of a table and returns the new length of the table.

```lua
table:push(t, v)
```

**Parameters**

- `t` (`table`) - The table to push the element to.

- `v` (`any`) - The element to push to the table.


**Returns**

`number` - The new length of the table.

**Examples**

```lua
table:push({1, 2, 3}, 4)
-- 4
```

## table:shift

Removes and returns the first element of a table.

```lua
table:shift(t)
```

**Parameters**

- `t` (`table`) - The table to shift the first element from.


**Returns**

`any` - The first element of the table.

**Examples**

```lua
table:shift({1, 2, 3})
-- 1
```

## table:uniform_type

Checks if all elements in the table are of the same type.

```lua
table:uniform_type(t, typ)
```

**Parameters**

- `t` (`table`) - The table to check.

- `typ` (`string`) - The type to check for.


**Returns**

`boolean` - True if all elements are of the same type, false otherwise.

**Examples**

```lua
table:uniform_type({1, 2, 3}, "number")
-- true
```

## table:unshift

Adds an element to the beginning of a table and returns the new length of the table.

```lua
table:unshift(t, v)
```

**Parameters**

- `t` (`table`) - The table to unshift the element to.

- `v` (`any`) - The element to unshift to the table.


**Returns**

`number` - The new length of the table.

**Examples**

```lua
table:unshift({2, 3, 4}, 1)
-- 4
```

## table:values

Takes a table and returns a new table with the values of the original table.

```lua
table:values(t)
```

**Parameters**

- `t` (`table`) - The table to get the values from.


**Returns**

`table` - A new table with the values of the original table.

**Examples**

```lua
table:values({a = 1, b = 2, c = 3})
-- {1, 2, 3}
```

