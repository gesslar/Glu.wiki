# fd

## glu.fd:dir_file

```lua
glu.fd:dir_file(path, dir_required)
```

Parameters:

- `path`: The path to split. (Required)
- `dir_required`: Whether the directory is required (default false). (Optional)

Returns:

- `string|nil, string|nil`: A table with the directory and file, or nil if the path is invalid.

Splits a path into a directory and file.

Example:

```lua
local dir, file = glu.fd:dir_file("/path/to/file.txt")
```

Returns:

```lua
"/path/to", "file.txt"
```

## glu.fd:file_exists

```lua
glu.fd:file_exists(path)
```

Parameters:

- `path`: The path to check. (Required)

Returns:

- `boolean`: Whether the file exists.

Checks if a file exists.

Example:

```lua
local exists = glu.fd:file_exists("/path/to/file.txt")
```

Returns:

```lua
true
```

## glu.fd:dir_exists

```lua
glu.fd:dir_exists(path)
```

Parameters:

- `path`: The path to check. (Required)

Returns:

- `boolean`: Whether the directory exists.

Checks if a directory exists.

Example:

```lua
local exists = glu.fd:dir_exists("/path/to/directory")
```

Returns:

```lua
true
```

## glu.fd:read_file

```lua
glu.fd:read_file(path, binary)
```

Parameters:

- `path`: The path to the file. (Required)
- `binary`: Whether the file is binary (default false). (Optional)

Returns:

- `... any`: The contents of the file.

Reads a file.

Example:

```lua
local data = glu.fd:read_file("/path/to/file.txt")
```

Returns:

```lua
"File contents"
```

## glu.fd:write_file

```lua
glu.fd:write_file(path, data, overwrite, binary)
```

Parameters:

- `path`: The path to the file. (Required)
- `data`: The data to write to the file. (Required)
- `overwrite`: Whether to overwrite the file (default false). (Optional)
- `binary`: Whether the file is binary (default false). (Optional)

Returns:

- `string, table`: The path and attributes of the file.

Writes to a file.

Example:

```lua
local path, attributes = glu.fd:write_file("/path/to/file.txt", "New content", true)
```

Returns:

```lua
"/path/to/file.txt", { ... }
```

## glu.fd:fix_path

```lua
glu.fd:fix_path(path)
```

Parameters:

- `path`: The path to fix. (Required)

Returns:

- `string`: The fixed path.

Fixes the path by replacing backslashes with forward slashes.

Example:

```lua
local fixedPath = glu.fd:fix_path("C:\\path\\to\\file.txt")
```

Returns:

```lua
"C:/path/to/file.txt"
```
