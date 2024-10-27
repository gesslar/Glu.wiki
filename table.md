# table

## table:allocate

Allocates a new table based on the source and spec.

```lua
table:allocate(source, spec)
```

**Parameters**

- `source` (`table`) - The source table to allocate from.

- `spec` (`any`) - The spec to allocate the new table with.


**Returns**

`table` - A new table allocated from the source and spec.

## table:distinct

Takes a table and returns a new table with the distinct elements of the original table.

```lua
table:distinct(t)
```

**Parameters**

- `t` (`table`) - The table to get the distinct elements from.


**Returns**

`table` - A new table with the distinct elements of the original table.

## table:is_associative

Checks if a table is associative (has non-integer keys).

```lua
table:is_associative(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is associative, false otherwise.

## table:is_indexed

Checks if a table is indexed (like an array).

```lua
table:is_indexed(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is indexed, false otherwise.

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

## table:pop

Removes and returns the last element of a table.

```lua
table:pop(t)
```

**Parameters**

- `t` (`table`) - The table to pop the last element from.


**Returns**

`any` - The last element of the table.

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

## table:shift

Removes and returns the first element of a table.

```lua
table:shift(t)
```

**Parameters**

- `t` (`table`) - The table to shift the first element from.


**Returns**

`any` - The first element of the table.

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

## table:values

Takes a table and returns a new table with the values of the original table.

```lua
table:values(t)
```

**Parameters**

- `t` (`table`) - The table to get the values from.


**Returns**

`table` - A new table with the values of the original table.

