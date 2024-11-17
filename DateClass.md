# DateClass

## date.shms

Converts a number of seconds into a human-readable string. By default, the
result is returned as a table of three strings. However, if the `as_string`
parameter is provided, the result is returned as a single string.

**Parameters**

- `seconds` (`number`) - The number of seconds to convert.
- `as_string` (`boolean?`) - Whether to return the result as a string.

**Returns**

`string[]|string` - The resulting string or table of strings.

