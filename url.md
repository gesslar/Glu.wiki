# url

## url.decode

Decodes a string that has been URL-encoded. Useful for decoding query
parameters into a more readable format.


```lua
url.decode(str)
```

**Parameters**

- `str` (`string`) - The URL-encoded string to decode.


**Returns**

`string` - The decoded string.

**Examples**

```lua
url:decode("This%20string%20is%20now%20readable%21%21%21")
-- "This string is now readable!!!"
```

## url.decode_params

Parses a query string into a table of key-value pairs.


```lua
url.decode_params(query_string)
```

**Parameters**

- `query_string` (`string`) - The query string to parse.


**Returns**

`table` - A table containing the parsed key-value pairs.

**Examples**

```lua
url:decode_params("name=John&age=30")
-- { name = "John", age = "30" }
```

## url.encode

Encodes a string into a URL-encoded string. Useful for encoding query
parameters into a URL before sending it to a server.


```lua
url.encode(str)
```

**Parameters**

- `str` (`string`) - The string to encode.


**Returns**

`string` - The URL-encoded string.

**Examples**

```lua
url:encode("This string is now usable in a URL.")
-- "This%20string%20is%20now%20usable%20in%20a%20URL%2E"
```

## url.encode_params

Encodes a table of key-value pairs into a query string.


```lua
url.encode_params(params)
```

**Parameters**

- `params` (`table`) - The table of key-value pairs to encode.


**Returns**

`string` - The encoded query string.

**Examples**

```lua
url:encode_params({ name = "John", age = "30" })
-- "name=John&age=30"
```

## url.parse

Parses a URL into its components.


```lua
url.parse(url)
```

**Parameters**

- `url` (`string`) - The URL to parse.


**Returns**

`table` - A table containing the parsed URL components.

**Examples**

```lua
url:parse("https://example.com/path/dosomething?name=John&age=30")
-- {
--   protocol = "https",
--   host = "example.com",
--   port = 443,
--   path = "path/dosomething",
--   file = "dosomething",
--   params = {
--     age = "30",
--     name = "John"
--   }
-- }
```

