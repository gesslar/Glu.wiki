# table

## table.add

Adds two associative tables together, merging the second table into the
first. Keys in the second table that already exist in the first table
will overwrite the value in the first table.

This operation is destructive and modifies the original table,
consequently, it is not necessary to capture the return value.



```lua
table.add(tbl, value)
```

**Parameters**

- `tbl` (`table`) - The table to add the value to.

- `value` (`table`) - The table to add to the first table.


**Returns**

`table` - The first table with the second table added.

**Examples**

```lua
table.add({a = 1, b = 2}, {c = 3, d = 4})
-- {a = 1, b = 2, c = 3, d = 4}

table.add({a = 1, b = 2}, {c = 3, d = 4}, 1)
-- {a = 1, c = 3, d = 4, b = 2}
```

## table.allocate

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
table.allocate(source, spec)
```

**Parameters**

- `source` (`table`) - The source table to allocate from.

- `spec` (`table|function|any`) - The spec to allocate the new table with.


**Returns**

`table` - A new table allocated from the source and spec.

**Examples**

```lua
table.allocate({"a", "b", "c"}, "x")
-- {a = "x", b = "x", c = "x"}
```
```lua
table.allocate({"a","b","c"}, {1, 2, 3})
-- {a = 1, b = 2, c = 3}
```
```lua
table.allocate({ "a", "b", "c" }, function(k, v)
  return string.byte(v)
end)
-- {a = 97, b = 98, c = 99}
```

## table.associative

Checks if a table is associative (has non-integer keys).

Returns true if the table is associative (has non-integer keys).


```lua
table.associative(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is associative, false otherwise.

**Examples**

```lua
table.associative({a = 1, b = 2, c = 3})
-- true
```

## table.chunk

Returns a table of tables, each containing a slice of the original table
of specified size. If there are not enough elements to fill the last
chunk, the last chunk will contain the remaining elements.

```lua
table.chunk(t, size)
```

**Parameters**

- `t` (`table`) - The table to chunk.

- `size` (`number`) - The size of each chunk.


**Returns**

`table` - A table of tables, each containing a slice of the original table.

**Examples**

```lua
table.chunk({1, 2, 3, 4, 5}, 2)
-- {{1, 2}, {3, 4}, {5}}
```

## table.concat

Creates a new table by concatenating the original table with any
additional arrays and/or values. If the arguments contains tables, they
will be concatenated with the original table. Otherwise, the values will
be added to the end of the original table.
@param ... table|any - Additional tables and/or values to concatenate.

```lua
table.concat(tbl)
```

**Parameters**

- `tbl` (`table`) - The first table to concatenate.


**Returns**

`table` - A new table containing the concatenated tables.

**Examples**

```lua
table.concat({1}, 2, {3}, {{4}})
-- {1, 2, 3, {4}}
```

## table.drop

Returns a new table with the first n elements removed.

```lua
table.drop(tbl, n)
```

**Parameters**

- `tbl` (`table`) - The table to drop the first n elements from.

- `n` (`number`) - The number of elements to drop from the table.


**Returns**

`table` - A new table with the first n elements removed.

**Examples**

```lua
table.drop({1, 2, 3, 4, 5}, 3)
-- {4, 5}
```

## table.dropRight

Returns a new table with the last n elements removed.

```lua
table.dropRight(tbl, n)
```

**Parameters**

- `tbl` (`table`) - The table to drop the last n elements from.

- `n` (`number`) - The number of elements to drop from the table.


**Returns**

`table` - A new table with the last n elements removed.

**Examples**

```lua
table.dropRight({1, 2, 3, 4, 5}, 3)
-- {1, 2}
```

## table.element_of

Returns a random element from a list.

```lua
table.element_of(list)
```

**Parameters**

- `list` (`table`) - The list to choose an element from.


**Returns**

`any` - A random element from the list.

**Examples**

```lua
table.element_of({ 1, 2, 3 })
-- 2
```

## table.element_of_weighted

Returns a random element from a list, with each element having a weight.

```lua
table.element_of_weighted(list)
```

**Parameters**

- `list` (`table`) - The list to choose an element from.


**Returns**

`any` - A random element from the list.

**Examples**

```lua
table.element_of_weighted({ [1] = 10, [2] = 20, [3] = 70 })
-- 3
```

## table.fill

Fills a table with a value from the start index to the stop index. If the
start index is not provided, it will fill from the beginning of the table.
If the stop index is not provided, it will fill to the end of the table.

*Note: Filling a table with nil will essentially render it "empty".*


```lua
table.fill(tbl, value, start, stop)
```

**Parameters**

- `tbl` (`table`) - The table to fill.

- `value` (`any`) - The value to fill the table with.

- `start` (`number|nil`) - The start index to fill the table with.

- `stop` (`number|nil`) - The stop index to fill the table with.


**Returns**

`table` - The filled table.

**Examples**

```lua
table.fill({1, 2, 3, 4, 5}, "x")
-- {"x", "x", "x", "x", "x"}
```

## table.find

Returns the index of the first element in a table that satisfies a
predicate function.

```lua
table.find(tbl, fn)
```

**Parameters**

- `tbl` (`table`) - The table to find the index of the first element in.

- `fn` (`function`) - The predicate function to satisfy.


**Returns**

`number|nil` - The index of the first element that satisfies the predicate function, or nil if no element satisfies the predicate.

**Examples**

```lua
table.findIndex({1, 2, 3, 4, 5}, function(i, v) return v > 3 end)
-- 4
```

## table.findLast

Returns the index of the last element in a table that satisfies a
predicate function.

```lua
table.findLast(tbl, fn)
```

**Parameters**

- `tbl` (`table`) - The table to find the index of the last element in.

- `fn` (`function`) - The predicate function to satisfy.


**Returns**

`number|nil` - The index of the last element that satisfies the predicate function, or nil if no element satisfies the predicate.

**Examples**

```lua
table.findLastIndex({1, 2, 3, 4, 5}, function(i, v) return v > 3 end)
-- 4
```

## table.flatten

Flattens a table of tables into a single table.

```lua
table.flatten(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to flatten.


**Returns**

`table` - A new table containing the flattened table.

**Examples**

```lua
table.flatten({1, {2, {3, {4}}, 5}})
-- {1, 2, 3, 4, 5}
```

## table.flattenDeep

Flattens a table of tables into a single table recursively.

```lua
table.flattenDeep(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to flatten recursively.


**Returns**

`table` - A new table containing the flattened table.

**Examples**

```lua
table.flatten_deep({1, {2, {3, {4}}, 5}})
-- {1, 2, 3, 4, 5}
```

## table.functions

Returns a table of methods for a given table. A method is a function that
uses the `:` accessor syntax and the value of self is implicitly passed
to function.


```lua
table.functions(tbl, inherited)
```

**Parameters**

- `tbl` (`table`) - The table to get the methods from.

- `inherited` (`boolean`) - Whether to include inherited methods.


**Returns**

`table` - A table of the string names of the methods.

**Examples**

```lua
table.methods(object, true)
-- {"method1", "method2"}
```

## table.includes

Checks if a table includes a value.

```lua
table.includes(tbl, value)
```

**Parameters**

- `tbl` (`table`) - The table to check.

- `value` (`any`) - The value to check for.


**Returns**

`boolean` - Whether the table includes the value.

**Examples**

```lua
table.includes({1, 2, 3}, 2)
-- true
```

## table.indexed

Checks if a table is indexed (like an array).

Returns true if the table is indexed (like an array).


```lua
table.indexed(t)
```

**Parameters**

- `t` (`table`) - The table to check.


**Returns**

`boolean` - True if the table is indexed, false otherwise.

**Examples**

```lua
table.indexed({1, 2, 3})
-- true
```

## table.inherits

Checks if a caller inherits from a base class.

```lua
table.inherits(caller, base_class)
```

**Parameters**

- `caller` (`table`) - The caller to check.

- `base_class` (`table`) - The base class to check against.


**Returns**

`boolean` - Whether the caller inherits from the base class.

**Examples**

```lua
table.inherits(object, base_class)
-- true
```

## table.initial

Returns a new table with the last element removed.

```lua
table.initial(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to remove the last element from.


**Returns**

`table` - A new table with the last element removed.

**Examples**

```lua
table.initial({1, 2, 3, 4, 5})
-- {1, 2, 3, 4}
```

## table.is_object

Checks if a table is an object.


```lua
table.is_object(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to check.


**Returns**

`boolean` - Whether the table is an object.

**Examples**

```lua
local object1 = {1,2,3}
local object2 = {}
setmetatable(object2, { __index = object1 })

table.object(object1)
-- false
table.object(object2)
-- true
```

## table.map

Takes a table and a function and returns a new table with the function
applied to each element of the original table.
@param ... any - Additional arguments to pass to the function.

```lua
table.map(t, fn)
```

**Parameters**

- `t` (`table`) - The table to map over.

- `fn` (`function`) - The function to apply to each element of the table.


**Returns**

`table` - A new table with the function applied to each element.

**Examples**

```lua
table.map({1, 2, 3}, function(k, v) return v * 2 end)
-- {2, 4, 6}
```

## table.n_add

Merge a second indexed table into a first indexed table. At a given
index, the second table is inserted into the first table. Effectively,
the second table is expanded and then inserted into the first table.

If an index is provided, the second table will be inserted at that index.
Otherwise, the second table will be inserted at the end of the first
table.

This operation is destructive and modifies the original table,
consequently, it is not necessary to capture the return value.



```lua
table.n_add(tbl1, tbl2, index)
```

**Parameters**

- `tbl1` (`table`) - The table to add the value to.

- `tbl2` (`table`) - The table to add to the indexed table.

- `index` (`number`) - The index to add the value to.


**Returns**

`table` - The indexed table with the value added.

**Examples**

```lua
table.n_add({"a", "b", "c"}, {"d", "e", "f"})
-- {"a", "b", "c", "d", "e", "f"}

table.n_add({{a = 1}, {b = 2}, {c = 3}}, {{d = 4}, {e = 5}, {f = 6}}, 2)
-- {{a = 1}, {b = 2}, {d = 4}, {e = 5}, {f = 6}, {c = 3}}
```

## table.n_cast

Casts a value to an indexed table if it is not already one.

@param ...any - The value to cast.


```lua
table.n_cast()
```

**Returns**

`table` - A new indexed table with the value or the value itself if it is already indexed.

**Examples**

```lua
table.n_cast(1)
-- {1}
```

## table.n_distinct

Takes a table and returns a new table with the distinct elements of the original table.

```lua
table.n_distinct(t)
```

**Parameters**

- `t` (`table`) - The table to get the distinct elements from.


**Returns**

`table` - A new table with the distinct elements of the original table.

**Examples**

```lua
table.n_distinct({1, 2, 2, 3, 4, 4, 5})
-- {1, 2, 3, 4, 5}
```

## table.n_uniform

Checks if all elements in the table are of the same type. If type is not
provided, it will check if all elements are of the same type as the first
element in the table.

```lua
table.n_uniform(t, typ)
```

**Parameters**

- `t` (`table`) - The table to check.

- `typ` (`string|nil`) - The type to check for. (Optional)


**Returns**

`boolean` - True if all elements are of the same type, false otherwise.

**Examples**

```lua
table.n_uniform({1, 2, 3}, "number")
-- true
```

## table.newWeak

Creates a new table with weak references. Valid options are "v" for
weak values, "k" for weak keys, and "kv" or "vk" for weak keys and
values.

```lua
table.newWeak(opt)
```

**Parameters**

- `opt` (`string`) - The reference type.


**Returns**

`table` - A new table with weak references.

**Examples**

```lua
table.new_weak("v")
-- A table with weak value references
```

## table.pop

Removes and returns the last element of a table.

```lua
table.pop(t)
```

**Parameters**

- `t` (`table`) - The table to pop the last element from.


**Returns**

`any` - The last element of the table.

**Examples**

```lua
table.pop({1, 2, 3})
-- 3
```

## table.protect_function

Protects a function so that it can only be called by inheriting classes.

```lua
table.protect_function(object, function_name)
```

**Parameters**

- `object` (`table`) - The object to protect the function on.

- `function_name` (`string`) - The name of the function to protect.


**Examples**

```lua
table.protect_function(object, "function_name")
```

## table.protect_variable

Protects a variable so that it can only be accessed by inheriting
classes.

```lua
table.protect_variable(object, var_name)
```

**Parameters**

- `object` (`table`) - The object to protect the variable on.

- `var_name` (`string`) - The name of the variable to protect.


**Examples**

```lua
table.protect_variable(object, "var_name")
```

## table.pull

Returns a table with all of the specified values removed. This operation
is destructive and modifies the original table, consequently, it is not
necessary to capture the return value.
@param ... any - The values to remove from the table.

```lua
table.pull(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to remove the values from.


**Returns**

`table` - A table with the specified values removed.

**Examples**

```lua
table.pull({ 1, 5, 2, 4, 5, 2, 3, 4, 5, 1 }, 2, 5)
-- { 1, 4, 3, 4, 1 }
```

## table.push

Adds an element to the end of a table and returns the new length of the table.

```lua
table.push(t, v)
```

**Parameters**

- `t` (`table`) - The table to push the element to.

- `v` (`any`) - The element to push to the table.


**Returns**

`number` - The new length of the table.

**Examples**

```lua
table.push({1, 2, 3}, 4)
-- 4
```

## table.reduce

Reduces a table to a single value using a function.

```lua
table.reduce(t, fn, initial)
```

**Parameters**

- `t` (`table`) - The table to reduce.

- `fn` (`function`) - The function to reduce the table with.

- `initial` (`any`) - The initial value to reduce the table with.


**Returns**

`any` - The reduced value.

**Examples**

```lua
table.reduce({1, 2, 3}, function(acc, v) return acc + v end, 0)
-- 6
```

## table.remove

Removes and returns a slice of a table from the start index to the stop
index. If the stop index is not provided, it will only remove the element
at the start index. A second return value is also provided containing the
removed slice.

```lua
table.remove(t, start, stop)
```

**Parameters**

- `t` (`table`) - The table to remove the slice from.

- `start` (`number`) - The start index of the slice.

- `stop` (`number|nil`) - The stop index of the slice.


**Returns**

`table` - A new table containing the removed slice.

**Examples**

```lua
table.remove({1, 2, 3, 4, 5}, 2, 4)
-- {1, 5}
-- {2, 3, 4}
```
```lua
table.remove({1, 2, 3, 4, 5}, 2)
-- {1, 3, 4, 5}
-- {2}
```

## table.reverse

Reverses the order of an indexed table. This operation is destructive and
modifies the original table, consequently, it is not necessary to capture
the return value.

```lua
table.reverse(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to reverse.


**Returns**

`table` - The reversed table.

**Examples**

```lua
table.reverse({1, 2, 3, 4, 5})
-- {5, 4, 3, 2, 1}
```

## table.shift

Removes and returns the first element of a table.

```lua
table.shift(t)
```

**Parameters**

- `t` (`table`) - The table to shift the first element from.


**Returns**

`any` - The first element of the table.

**Examples**

```lua
table.shift({1, 2, 3})
-- 1
```

## table.slice

Returns a slice of a table from the start index to the stop index. If the
stop index is not provided, it will slice to the end of the table.


```lua
table.slice(t, start, stop)
```

**Parameters**

- `t` (`any`) - The table to slice.

- `start` (`number`) - The start index of the slice.

- `stop` (`number|nil`) - The stop index of the slice.


**Returns**

`table` - A new table containing the slice of the original table.

**Examples**

```lua
table.slice({1, 2, 3, 4, 5}, 2, 4)
-- {2, 3, 4}
```
```lua
table.slice({1, 2, 3, 4, 5}, 2)
-- {2, 3, 4, 5}
```

## table.uniq

Returns a new table with duplicate values removed. This operation is
destructive and modifies the original table, consequently, it is not
necessary to capture the return value. The first instance of each value
is retained.

```lua
table.uniq(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to remove duplicates from.


**Returns**

`table` - A new table with duplicates removed.

**Examples**

```lua
table.uniq({1, 2, 3, 4, 5, 1, 2, 3})
-- {1, 2, 3, 4, 5}
```

## table.unshift

Adds an element to the beginning of a table and returns the new length of the table.

```lua
table.unshift(t, v)
```

**Parameters**

- `t` (`table`) - The table to unshift the element to.

- `v` (`any`) - The element to unshift to the table.


**Returns**

`number` - The new length of the table.

**Examples**

```lua
table.unshift({2, 3, 4}, 1)
-- 4
```

## table.unzip

Unzips a table of tables into a table of tables.

```lua
table.unzip(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to unzip.


**Returns**

`table` - A table of tables.

**Examples**

```lua
table.unzip({{1, 2}, {3, 4}, {5, 6}})
-- {{1, 3, 5}, {2, 4, 6}}
```

## table.values

Takes a table and returns a new table with the values of the original table.

```lua
table.values(t)
```

**Parameters**

- `t` (`table`) - The table to get the values from.


**Returns**

`table` - A new table with the values of the original table.

**Examples**

```lua
table.values({a = 1, b = 2, c = 3})
-- {1, 2, 3}
```

## table.walk

Walks over a table, returning an iterator.

```lua
table.walk(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to walk over.


**Returns**

`function` - The iterator function.

**Examples**

```lua
for i, v in table.walk({1, 2, 3, 4, 5}) do
  print(i, v) -- prints 1=1, 2=2, 3=3, 4=4, 5=5
end
```

## table.weak

Checks if a table has weak references.

```lua
table.weak(tbl)
```

**Parameters**

- `tbl` (`table`) - The table to check.


**Returns**

`boolean` - Whether the table has weak references.

**Examples**

```lua
table.weak(table.new_weak("v"))
-- true
```

## table.zip

Zips multiple tables together. The tables must all be of the same length.
@param ... table - The tables to zip together.

```lua
table.zip()
```

**Returns**

`table` - A new table containing the zipped tables.

**Examples**

```lua
table.zip({1, 2, 3}, {4, 5, 6}, {7, 8, 9})
-- {{1, 4, 7}, {2, 5, 8}, {3, 6, 9}}
```

