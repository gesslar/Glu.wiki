# http

## http.delete

Makes a DELETE request to the given URL.

The options table may consist of the following keys:

- `url` (`string`) - The URL to request.
- `headers` (`table`) - The headers to send with the request.


```lua
http.delete(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.delete({
  url = "http://example.com/file.txt"
}, function(response) end)
```

## http.download

Downloads a file from the given URL and saves it to the specified path.
You may certainly also use the `get` or `request` methods to download a
file, however, this is a bit more convenient as it does some checking
for you.


```lua
http.download(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.download({
  url = "http://example.com/file.txt",
  saveTo = "path/to/file.txt"
}, function(response) end)
```

## http.get

Makes a GET request to the given URL.

The options table may consist of the following keys:

- `url` (`string`) - The URL to request.
- `headers` (`table`) - The headers to send with the request.


```lua
http.get(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.get({
  url = "http://example.com/file.txt"
}, function(response) end)
```

## http.post

Makes a POST request to the given URL.

The options table may consist of the following keys:

- `url` (`string`) - The URL to request.
- `headers` (`table`) - The headers to send with the request.


```lua
http.post(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.post({
  url = "http://example.com/file.txt"
}, function(response) end)
```

## http.put

Makes a PUT request to the given URL.

The options table may consist of the following keys:

- `url` (`string`) - The URL to request.
- `headers` (`table`) - The headers to send with the request.


```lua
http.put(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.put({
  url = "http://example.com/file.txt"
}, function(response) end)
```

## http.request

Makes a request to the given URL. Use this option for any HTTP method
that is not: `GET`, `POST`, `PUT`, or `DELETE`.

The options table may consist of the following keys:

- `url` (`string`) - The URL to request.
- `method` (`string`) - The HTTP method to use.
- `headers` (`table`) - The headers to send with the request.


```lua
http.request(options, cb)
```

**Parameters**

- `options` (`table`) - The options for the request.

- `cb` (`function|nil`) - The callback function.


**Returns**

`table` - The HTTP request object.

**Examples**

```lua
http.request({
  url = "http://example.com/file.txt"
}, function(response) end)
```

