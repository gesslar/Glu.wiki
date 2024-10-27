# fd

## fd:dir_exists

Checks if a directory exists.

```lua
fd:dir_exists(path)
```

**Parameters**

- `path` (`string`) - The path to check.


**Returns**

`boolean` - Whether the directory exists.

**Examples**

```lua
fd:dir_exists("path/to/directory")
-- true
```

## fd:dir_file

Splits a path into a directory and file.

If the directory is required and does not exist, nil is returned.



```lua
fd:dir_file(path, dir_required)
```

**Parameters**

- `path` (`string`) - The path to split.

- `dir_required` (`boolean`) - Whether the directory is required (Optional. Default is false).


**Returns**

`string|nil,string|nil` - A table with the directory and file, or nil if the path is invalid.

**Examples**

```lua
fd:dir_file("path/to/file.txt")
-- "path/to", "file.txt"
```


## fd:file_exists

Checks if a file exists.

```lua
fd:file_exists(path)
```

**Parameters**

- `path` (`string`) - The path to check.


**Returns**

`boolean` - Whether the file exists.

**Examples**

```lua
fd:file_exists("path/to/file.txt")
-- true
```

## fd:fix_path

Fix es a path.

```lua
fd:fix_path(path)
```

**Parameters**

- `path` (`string`) - The path to fix.


**Returns**

`string` - The fixed path.

**Examples**

```lua
fd:fix_path("path\\to\\file.txt")
-- "path/to/file.txt"
```

## fd:read_file

Reads a file.

```lua
fd:read_file(path, binary)
```

**Parameters**

- `path` (`string`) - The path to the file.

- `binary` (`boolean`) - Whether the file is binary (default false).


**Returns**

`...` - any - The contents of the file.

**Examples**

```lua
fd:read_file("path/to/file.txt")
-- "contents of file"
```

## fd:write_file

Writes to a file.

```lua
fd:write_file(path, data, overwrite, binary)
```

**Parameters**

- `path` (`string`) - The path to the file.

- `data` (`string`) - The data to write to the file.

- `overwrite` (`boolean`) - Whether to overwrite the file (default false).

- `binary` (`boolean`) - Whether the file is binary (default false).


**Returns**

`string|nil,string|nil,number|nil` - The path to the file, the data written, and the error code.

**Examples**

```lua
fd:write_file("path/to/file.txt", "contents of file")
-- "path/to/file.txt", "contents of file", nil
```

