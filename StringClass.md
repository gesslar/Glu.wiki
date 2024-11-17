# StringClass

## string.append

Appends one string to another if it is not already present.

**Parameters**

- `str` (`string`) - The string to append to.
- `suffix` (`string`) - The suffix to append to the string.

**Returns**

`string` - The resulting string.

## string.capitalize

Capitalizes the first character of a string.

**Parameters**

- `str` (`string`) - The string to capitalize.

**Returns**

`string` - The capitalized string.

## string.contains

Checks if a string contains a pattern. This function uses PCRE regex. The
pattern must not contain "^" or "$". If you wish to check for a pattern at
the beginning or end of a string, use `string.starts_with` or `string.ends_with`.

**Parameters**

- `str` (`string`) - The string to check.
- `pattern` (`string`) - The pattern to check for.

**Returns**

`boolean` - Whether the string contains the pattern.

## string.ends_with

Checks if a string ends with a given pattern. This function uses PCRE regex.
If the pattern does not end with "$", it is appended with "$".

**Parameters**

- `str` (`string`) - The string to check.
- `ending` (`string`) - The pattern to check for.

**Returns**

`boolean` - Whether the string ends with the pattern.

## string.format_number

Formats a number with thousands separators and decimal places. Can be
a number or a string.

The thousands and decimal separators default to "," and ".", respectively.
If you wish to specify a decimal separator without a thousands separator,
you can pass `nil` as the thousands separator.

**Parameters**

- `number` (`number|string`) - The number to format.
- `thousands` (`string?`) - The thousands separator.
- `decimal` (`string?`) - The decimal separator.

**Returns**

`string` - The formatted number.

## string.ltrim

Removes whitespace from the left side of a string.

**Parameters**

- `str` (`string`) - The string to remove whitespace from.

**Returns**

`string` - The resulting string without whitespace on the left.

## string.parse_formatted_number

Parses a string formatted with thousands and decimal separators into a number.

**Parameters**

- `str` (`string`) - The string to parse.
- `thousands` (`string?`) - The thousands separator.
- `decimal` (`string?`) - The decimal separator.

**Returns**

`number` - The parsed number.

## string.prepend

Prepends a string to another string if it is not already present.

**Parameters**

- `str` (`string`) - The string to prepend to.
- `prefix` (`string`) - The prefix to prepend to the string.

**Returns**

`string` - The resulting string.

## string.replace

Replaces a pattern in a string with a replacement string. This function uses
PCRE regex.

**Parameters**

- `str` (`string`) - The string to replace the pattern in.
- `pattern` (`string`) - The pattern to replace.
- `replacement` (`string`) - The replacement string.

**Returns**

`string` - The resulting string.

## string.rtrim

Removes whitespace from the right side of a string.

**Parameters**

- `str` (`string`) - The string to remove whitespace from.

**Returns**

`string` - The resulting string without whitespace on the right.

## string.split

Splits a string into an array of strings using a delimiter.

**Parameters**

- `str` (`string`) - The string to split.
- `delimiter` (`string`) - The delimiter to split the string by.

**Returns**

`string[]` - The resulting array of strings.

## string.starts_with

Checks if a string starts with a given pattern. This function uses PCRE regex.
If the pattern does not start with "^", it is prepended with "^".

**Parameters**

- `str` (`string`) - The string to check.
- `start` (`string`) - The pattern to check for.

**Returns**

`boolean` - Whether the string starts with the pattern.

## string.strip_linebreaks

Strips line breaks from a string.

**Parameters**

- `str` (`string`) - The string to strip line breaks from.

**Returns**

`string` - The resulting string without line breaks.

## string.trim

Trims whitespace from the beginning and end of a string.

**Parameters**

- `str` (`string`) - The string to trim.

**Returns**

`string` - The trimmed string.

## string.walk

Walks through a string, splitting it into an array of strings using a
delimiter. This function returns an iterator.

**Parameters**

- `input` (`string`) - The string to walk through.
- `delimiter` (`string`) - The delimiter to split the string by.

**Returns**

`function` - The iterator function.

