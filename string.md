# string

## string.capitalize

Capitalizes the first character of a string.


```lua
string.capitalize(str)
```

**Parameters**

- `str` (`string`) - The string to capitalize.


**Returns**

`string` - The capitalized string.

**Examples**

```lua
string.capitalize("hello")
-- "Hello"
```

## string.ltrim

Trims whitespace from the left side of a string.


```lua
string.ltrim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string.ltrim("  hello  ")
-- "hello  "
```

## string.replace

Replaces all occurrences of a pattern in a string.


```lua
string.replace(str, pattern, replacement)
```

**Parameters**

- `str` (`string`) - The string to replace occurrences in.

- `pattern` (`string`) - The pattern to replace.

- `replacement` (`string`) - The replacement string.


**Returns**

`string` - The string with occurrences replaced.

**Examples**

```lua
string.replace("hello world", "o", "a")
-- "hella warld"
```

## string.rtrim

Trims whitespace from the right side of a string.


```lua
string.rtrim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string.rtrim("  hello  ")
-- "  hello"
```

## string.split

Splits a string into a table of strings.



```lua
string.split(str, delimiter)
```

**Parameters**

- `str` (`string`) - The string to split.

- `delimiter` (`string`) - The delimiter to split the string by. (Optional, defaults to ".")


**Returns**

`table` - The split string.

**Examples**

```lua
string.split("hello world", " ")
-- {"hello", "world"}

string.split("hello.world")
-- {"hello", "world"}
```

## string.strip_linebreaks

Strips line breaks from a string.


```lua
string.strip_linebreaks(str)
```

**Parameters**

- `str` (`string`) - The string to strip line breaks from.


**Returns**

`string` - The string with line breaks removed.

**Examples**

```lua
string.strip_linebreaks("hello\nworld")
-- "helloworld"
```

## string.trim

Trims whitespace from the beginning and end of a string.


```lua
string.trim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string.trim("  hello  ")
-- "hello"
```

## string.walk

Walks over a string or table, splitting the string and returning an iterator.


```lua
string.walk(input, delimiter)
```

**Parameters**

- `input` (`string`) - The string to walk over.

- `delimiter` (`string`) - The delimiter to split the string by. (Optional, defaults to ".")


**Returns**

`function` - The iterator function.

**Examples**

```lua
for i, part in string.walk("hello.world") do
  print(i, part) -- prints 1=hello, 2=world
end
```

