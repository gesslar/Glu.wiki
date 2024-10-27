# string

## string:capitalize

Capitalizes the first character of a string.


```lua
string:capitalize(str)
```

**Parameters**

- `str` (`string`) - The string to capitalize.


**Returns**

`string` - The capitalized string.

**Examples**

```lua
string:capitalize("hello")
-- "Hello"
```

## string:ltrim

Trims whitespace from the left side of a string.


```lua
string:ltrim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string:ltrim("  hello  ")
-- "hello  "
```

## string:rtrim

Trims whitespace from the right side of a string.


```lua
string:rtrim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string:rtrim("  hello  ")
-- "  hello"
```

## string:strip_linebreaks

Strips line breaks from a string.


```lua
string:strip_linebreaks(str)
```

**Parameters**

- `str` (`string`) - The string to strip line breaks from.


**Returns**

`string` - The string with line breaks removed.

**Examples**

```lua
string:strip_linebreaks("hello\nworld")
-- "helloworld"
```

## string:trim

Trims whitespace from the beginning and end of a string.


```lua
string:trim(str)
```

**Parameters**

- `str` (`string`) - The string to trim.


**Returns**

`string` - The trimmed string.

**Examples**

```lua
string:trim("  hello  ")
-- "hello"
```

