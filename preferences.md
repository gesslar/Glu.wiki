# preferences

## glu.preferences:load_prefs

```lua
glu.preferences:load_prefs(pkg, file, defaults)
```

Parameters:

- `pkg`: The package name. (Optional. Default is nil.)
- `file`: The file name. (Required)
- `defaults`: The default values. (Required)

Returns:

- The loaded preferences.

Loads preferences from a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be loaded from the
profile directory.

Example:

```lua
glu.preferences:load_prefs("my_package", "my_file.lua", {a = 1, b = 2})
```

Returns:

```lua
{a = 1, b = 2}
```

## glu.preferences:save_prefs

```lua
glu.preferences:save_prefs(pkg, file, prefs)
```

Parameters:

- `pkg`: The package name. (Optional. Default is nil.)
- `file`: The file name. (Required)
- `prefs`: The preferences to save. (Required)

Saves preferences to a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be saved to the
profile directory.

Example:

```lua
glu.preferences:save_prefs("my_package", "my_file.lua", {a = 1, b = 2})
```

Returns:

```lua
nil
```
