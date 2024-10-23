# http

## glu.http:download

```lua
glu.http:download(options, cb)
```

Parameters:

- `options`: A table containing options for the download. (Required)
- `cb`: A callback function to handle the response. (Required)

Downloads a resource using the specified options.

Example:

```lua
glu.http:download({ url = "http://example.com/file.txt", saveTo = "/path/to/save.txt" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.

## glu.http:get

```lua
glu.http:get(options, cb)
```

Parameters:

- `options`: A table containing options for the GET request. (Required)
- `cb`: A callback function to handle the response. (Required)

Sends a GET request to the specified URL.

Example:

```lua
glu.http:get({ url = "http://example.com" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.

## glu.http:post

```lua
glu.http:post(options, cb)
```

Parameters:

- `options`: A table containing options for the POST request. (Required)
- `cb`: A callback function to handle the response. (Required)

Sends a POST request to the specified URL.

Example:

```lua
glu.http:post({ url = "http://example.com", data = "Hello World" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.

## glu.http:put

```lua
glu.http:put(options, cb)
```

Parameters:

- `options`: A table containing options for the PUT request. (Required)
- `cb`: A callback function to handle the response. (Required)

Sends a PUT request to the specified URL.

Example:

```lua
glu.http:put({ url = "http://example.com", data = "Updated Data" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.

## glu.http:delete

```lua
glu.http:delete(options, cb)
```

Parameters:

- `options`: A table containing options for the DELETE request. (Required)
- `cb`: A callback function to handle the response. (Required)

Sends a DELETE request to the specified URL.

Example:

```lua
glu.http:delete({ url = "http://example.com/resource" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.

## glu.http:request

```lua
glu.http:request(options, cb)
```

Parameters:

- `options`: A table containing options for the HTTP request. (Required)
- `cb`: A callback function to handle the response. (Required)

Sends an HTTP request based on the specified options.

Example:

```lua
glu.http:request({ url = "http://example.com", method = "PATCH" }, function(response)
  print(response.data)
end)
```

Returns:

- A new HTTP request object.
