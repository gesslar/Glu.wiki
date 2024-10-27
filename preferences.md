# preferences

## preferences:load_prefs

Loads preferences from a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be loaded from the
profile directory.

```lua
preferences:load_prefs(pkg, file, defaults)
```

**Parameters**

- `pkg` (`string|nil`) - The package name. (Optional. Default is nil.)

- `file` (`string`) - The file name.

- `defaults` (`table`) - The default values.


**Returns**

`table` - The loaded preferences.

## preferences:save_prefs

Saves preferences to a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be saved to the
profile directory.

```lua
preferences:save_prefs(pkg, file, prefs)
```

**Parameters**

- `pkg` (`string|nil`) - The package name. (Optional. Default is nil.)

- `file` (`string`) - The file name.

- `prefs` (`table`) - The preferences to save.


**Returns**

`nil` - 

