# fd

## glu.fs:dir_file

```lua
glu.fs:dir_file(path, dir_required)
```

Parameters:

- `path`: The path to split. (Required)
- `dir_required`: Whether the directory is required (default false). (Optional)

Returns:

- `string|nil, string|nil`: A table with the directory and file, or nil if the path is invalid.

Splits a path into a directory and file.

Example:

```lua
local dir, file = glu.fs:dir_file("/path/to/file.txt")
```

Returns:

```lua
"/path/to", "file.txt"
```

## glu.fs:file_exists

```lua
glu.fs:file_exists(path)
```

Parameters:

- `path`: The path to check. (Required)

Returns:

- `boolean`: Whether the file exists.

Checks if a file exists.

Example:

```lua
local exists = glu.fs:file_exists("/path/to/file.txt")
```

Returns:

```lua
true
```

## glu.fs:dir_exists

```lua
glu.fs:dir_exists(path)
```

Parameters:

- `path`: The path to check. (Required)

Returns:

- `boolean`: Whether the directory exists.

Checks if a directory exists.

Example:

```lua
local exists = glu.fs:dir_exists("/path/to/directory")
```

Returns:

```lua
true
```

## glu.fs:read_file

```lua
glu.fs:read_file(path, binary)
```

Parameters:

- `path`: The path to the file. (Required)
- `binary`: Whether the file is binary (default false). (Optional)

Returns:

- `... any`: The contents of the file.

Reads a file.

Example:

```lua
local data = glu.fs:read_file("/path/to/file.txt")
```

Returns:

```lua
"File contents"
```

## glu.fs:write_file

```lua
glu.fs:write_file(path, data, overwrite, binary)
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
local path, attributes = glu.fs:write_file("/path/to/file.txt", "New content", true)
```

Returns:

```lua
"/path/to/file.txt", { ... }
```

## glu.fs:fix_path

```lua
glu.fs:fix_path(path)
```

Parameters:

- `path`: The path to fix. (Required)

Returns:

- `string`: The fixed path.

Fixes the path by replacing backslashes with forward slashes.

Example:

```lua
local fixedPath = glu.fs:fix_path("C:\\path\\to\\file.txt")
```

Returns:

```lua
"C:/path/to/file.txt"
```
