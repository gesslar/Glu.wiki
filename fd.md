# fd

## fd.assure_dir

Ensures that a directory exists.

```lua
fd.assure_dir(path)
```

**Parameters**

- `path` (`string`) - The path to the directory.


**Returns**

`table|nil,` - string|nil, number|nil - A table of created directories, the error message, and the error code.

**Examples**

```lua
fd.assure_dir("path/to/directory")
```

## fd.determine_root

Determines the root of a path.

```lua
fd.determine_root(path)
```

**Parameters**

- `path` (`string`) - The path to determine the root of.


**Returns**

`string|nil` - The root of the path, or nil if the path is invalid.

**Examples**

```lua
fd.determine_root("c:\\test\\moo")
-- "c:"
```

## fd.dir_empty

Checks if a directory is empty.

```lua
fd.dir_empty(path)
```

**Parameters**

- `path` (`string`) - The path to the directory.


**Returns**

`boolean` - Whether the directory is empty.

**Examples**

```lua
fd.dir_empty("/path/to/directory")
-- true
```

## fd.dir_exists

Checks if a directory exists.

```lua
fd.dir_exists(path)
```

**Parameters**

- `path` (`string`) - The path to check.


**Returns**

`boolean` - Whether the directory exists.

**Examples**

```lua
fd.dir_exists("path/to/directory")
-- true
```

## fd.dir_file

Splits a path into a directory and file.

If the directory is required and does not exist, nil is returned.



```lua
fd.dir_file(path, dir_required)
```

**Parameters**

- `path` (`string`) - The path to split.

- `dir_required` (`boolean`) - Whether the directory is required (Optional. Default is false).


**Returns**

`string|nil,string|nil` - A table with the directory and file, or nil if the path is invalid.

**Examples**

```lua
fd.dir_file("path/to/file.txt")
-- "path/to", "file.txt"
```


## fd.file_exists

Checks if a file exists.

```lua
fd.file_exists(path)
```

**Parameters**

- `path` (`string`) - The path to check.


**Returns**

`boolean` - Whether the file exists.

**Examples**

```lua
fd.file_exists("path/to/file.txt")
-- true
```

## fd.fix_path

Fixes a path to use forward slashes.

```lua
fd.fix_path(path)
```

**Parameters**

- `path` (`string`) - The path to fix.


**Returns**

`string,` - number - The fixed path and the number of replacements made.

**Examples**

```lua
fd.fix_path("path\\to\\file.txt")
-- "path/to/file.txt"
```

## fd.get_dir

Gets the files in a directory.

```lua
fd.get_dir(path, include_dots)
```

**Parameters**

- `path` (`string`) - The path to the directory.

- `include_dots` (`boolean`) - Whether to include the "." and ".." directories (default false).


**Returns**

`table` - A table of files in the directory.

**Examples**

```lua
fd.get_dir("/path/to/directory")
-- {"file1", "file2", "file3"}
```

## fd.read_file

Reads a file.

```lua
fd.read_file(path, binary)
```

**Parameters**

- `path` (`string`) - The path to the file.

- `binary` (`boolean`) - Whether the file is binary (default false).


**Returns**

`...` - any - The contents of the file.

**Examples**

```lua
fd.read_file("path/to/file.txt")
-- "contents of file"
```

## fd.rmdir

Removes a directory.

```lua
fd.rmdir(path)
```

**Parameters**

- `path` (`string`) - The path to the directory.


**Returns**

`boolean|nil,` - nil|string - Whether the directory was removed, or nil and the error message.

**Examples**

```lua
fd.rmdir("path/to/directory")
-- true
```

## fd.rmfile

Removes a file.

```lua
fd.rmfile(path)
```

**Parameters**

- `path` (`string`) - The path to the file.


**Returns**

`boolean|nil,` - nil|string - Whether the file was removed, or nil and the error message.

**Examples**

```lua
fd.rmfile("path/to/file.txt")
-- true
```

## fd.write_file

Writes to a file.

```lua
fd.write_file(path, data, overwrite, binary)
```

**Parameters**

- `path` (`string`) - The path to the file.

- `data` (`string`) - The data to write to the file.

- `overwrite` (`boolean`) - Whether to overwrite the file (default false).

- `binary` (`boolean`) - Whether the file is binary (default false).


**Returns**

`string|table` - The path to the file or nil, a table with the error and code, or the attributes of the file.

**Examples**

```lua
fd.write_file("path/to/file.txt", "contents of file")
-- "path/to/file.txt", "contents of file", nil
```

