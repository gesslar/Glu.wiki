# FdClass

## fd.determine_path_separator

Determines the path separator of a path.

**Parameters**

- `path` (`string`) - The path to determine the separator of.

**Examples**

```lua
fd.determine_path_separator("path\\to\\file.txt")
-- "\\"
```
@return string - The path separator.

## fd.determine_root

Determines the root of a path.

**Parameters**

- `path` (`string`) - The path to determine the root of.

**Examples**

```lua
fd.determine_root("c:\\test\\moo")
-- "c:"
```
@return string? - The root of the path, or nil if the path is invalid.

## fd.dir_empty

Checks if a directory is empty.

**Parameters**

- `path` (`string`) - The path to the directory.

**Examples**

```lua
fd.dir_empty("/path/to/directory")
-- true
```
@return boolean - Whether the directory is empty.

## fd.dir_file

Splits a path into a directory and file.

If the directory is required and does not exist, nil is returned.

**Parameters**

- `path` (`string`) - The path to split.
- `dir_required` (`boolean?`) - Whether the directory is required (Optional. Default is false).

**Examples**

```lua
fd.dir_file("path/to/file.txt")
-- "path/to", "file.txt"
```
@return string?,string? - A table with the directory and file, or nil if the path is invalid.

## fd.file_exists

Checks if a file exists.


**Parameters**

- `path` (`string`) - The path to check.

**Examples**

```lua
fd.file_exists("path/to/file/that/does/exist.txt")
-- true

fd.file_exists("file/that/definitely/doesnt/exist.mp3")
-- false
```
@return boolean - Whether the file exists.

## fd.fix_path

Fixes a path to use forward slashes.


**Parameters**

- `path` (`string`) - The path to fix.

**Examples**

```lua
fd.fix_path("path\\to\\file.txt")
-- "path/to/file.txt"

fd.fix_path("c:\\test\\moo")
-- "c:/test/moo"
```
@return string, number - The fixed path and the number of replacements made.

## fd.get_dir

Gets the files in a directory.

**Parameters**

- `path` (`string`) - The path to the directory.
- `include_dots` (`boolean?`) - Whether to include the "." and ".." directories (default false).

**Examples**

```lua
fd.get_dir("/path/to/directory")
-- {"file1", "file2", "file3"}
```
@return table - A table of files in the directory.

## fd.read_file

Reads a file.

**Parameters**

- `path` (`string`) - The path to the file.
- `binary` (`boolean?`) - Whether the file is binary (default false).

**Examples**

```lua
fd.read_file("path/to/file.txt")
-- "contents of file"
```
@return string|nil,string|nil,number|nil - The contents of the file, or nil, the error message, and the error code.

## fd.rmdir

Removes a directory.

**Parameters**

- `path` (`string`) - The path to the directory.

**Examples**

```lua
fd.rmdir("path/to/directory")
-- true
```
@return boolean?, string? - Whether the directory was removed, or nil and the error message.

## fd.rmfile

Removes a file.

**Parameters**

- `path` (`string`) - The path to the file.

**Examples**

```lua
fd.rmfile("path/to/file.txt")
-- true
```
@return boolean?, string? - Whether the file was removed, or nil and the error message.

## fd.root_dir_file

Gets the root of a path, as well as the directory and file.


**Parameters**

- `path` (`string`) - The path to get the root of.

**Examples**

```lua
fd.root_dir_file("c:\\test\\moo")
-- "c:", "test", "moo"
```

@return string?,string?,string? - The root, directory, and file, or nil if the path is invalid.

## fd.temp_dir

Creates a temporary directory.

@return string?, string?, number? - The path to the temporary directory, the error message, and the error code.

**Examples**

```lua
fd.temp_dir()
-- "path/to/temporary/directory", nil, nil
```

## fd.valid_path

Checks if a path is valid.

**Parameters**

- `path` (`string`) - The path to check.

**Examples**

```lua
fd.valid_path("path/to/file.txt")
-- true
```
@return boolean - Whether the path is valid.

## fd.valid_path_string

Checks if a path is valid.

**Parameters**

- `path` (`string`) - The path to check.

**Examples**

```lua
fd.valid_path_string("path/to/file.txt")
-- true
```
@return boolean - Whether the path is valid.

## fd.valid_path_table

Checks if a table of paths are valid.

**Parameters**

- `paths` (`table`) - The table of paths to check.

**Examples**

```lua
fd.valid_path_table({"path/to/file.txt", "path/to/directory"})
-- true
```
@return boolean - Whether the table of paths is valid.

## fd.valid_path_table_or_string

Checks if a path is valid.

**Parameters**

- `path` (`string|table`) - The path to check.

**Examples**

```lua
fd.valid_path_table_or_string({"path/to/file.txt", "path/to/directory"})
-- true
```
@return boolean - Whether the path is valid.

## fd.valid_paths

Checks if a table of paths are valid.

**Parameters**

- `paths` (`table`) - The table of paths to check.

**Examples**

```lua
fd.valid_paths({"path/to/file.txt", "path/to/directory"})
-- true
```
@return boolean - Whether the table of paths is valid.

## fd.write_file

Writes to a file.

**Parameters**

- `path` (`string`) - The path to the file.
- `data` (`string`) - The data to write to the file.
- `overwrite` (`boolean?`) - Whether to overwrite the file (default false).
- `binary` (`boolean?`) - Whether the file is binary (default false).

**Examples**

```lua
fd.write_file("path/to/file.txt", "contents of file")
-- "path/to/file.txt", "contents of file", nil
```
@return string|table - The path to the file or nil, a table with the error and code, or the attributes of the file.

