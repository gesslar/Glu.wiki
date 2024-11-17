# PreferencesClass

## preferences.load

Loads preferences from a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be loaded from the
profile directory.


**Parameters**

- `pkg` (`string?`) - The package name. (Optional. Default is nil.)
- `file` (`string`) - The file name.
- `defaults` (`table`) - The default values.

**Returns**

`table` - The loaded preferences.

**Examples**

```lua
preferences.load("my_package", "settings", { default_value = 1 })
```

## preferences.save

Saves preferences to a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be saved to the
profile directory.


**Parameters**

- `pkg` (`string?`) - The package name. (Optional. Default is nil.)
- `file` (`string`) - The file name.

**Examples**

```lua
preferences.save("my_package", "settings", { default_value = 1 })
```

@param prefs table # The preferences to save.

