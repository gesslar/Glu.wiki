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

## fd:dir_file

Splits a path into a directory and file.

```lua
fd:dir_file(path)
```

**Parameters**

- `path` (`string`) - The path to split.


**Returns**

`string|nil,string|nil` - A table with the directory and file, or nil if the path is invalid.

## fd:file_exists

Checks if a file exists.

```lua
fd:file_exists(path)
```

**Parameters**

- `path` (`string`) - The path to check.


**Returns**

`boolean` - Whether the file exists.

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


