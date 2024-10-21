# string

## glu.string:split

```lua
glu.string:split(str, delimiter)
```


Parameters:

- `str`: The string to split. (Required)
- `delimiter`: The delimiter to split the string by. (Required)

Returns:

- A table of substrings.

Splits a string into a table of substrings based on a delimiter.

Example:

```lua
glu.string:split("hello,world", ",")
```

Returns:

```lua
{"hello", "world"}
```


## glu.string:capitalize

```lua
glu.string:capitalize(str)
```

Parameters:

- `str`: The string to capitalize. (Required)

Returns:

- The capitalized string.

Capitalizes the first character of a string.

Example:

```lua
glu.string:capitalize("hello")
```


Returns:

```lua
"Hello"
```


## glu.string:trim

```lua
glu.string:trim(str)
```

Parameters:

- `str`: The string to trim. (Required)

Returns:

- The trimmed string.

Trims whitespace from the beginning and end of a string.

Example:

```lua
glu.string:trim("  hello  ")
```

Returns:

```lua
"hello"
```


## glu.string.ltrim

```lua
glu.string:ltrim(str)
```

Parameters:

- `str`: The string to left trim. (Required)

Returns:

- The left-trimmed string.

Trims whitespace from the left side of a string.

Example:

```lua
glu.string:ltrim("  hello  ")
```


Returns:

```lua
"hello  "
```


## glu.string.rtrim

```lua
glu.string:rtrim(str)
```

Parameters:

- `str`: The string to right trim. (Required)

Returns:

- The right-trimmed string.

Trims whitespace from the right side of a string.

Example:

```lua
glu.string:rtrim("  hello  ")
```


Returns:

```lua
"  hello"
```


## glu.string.strip_linebreaks

```lua
glu.string:strip_linebreaks(str)
```

Parameters:

- `str`: The string to strip line breaks from. (Required)

Returns:

- The string with line breaks removed.

Removes line breaks from a string.

Example:

```lua
glu.string:strip_linebreaks("hello\nworld")
```

Returns:

```lua
"helloworld"
```
