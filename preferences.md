# preferences

## preferences.load

Loads preferences from a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be loaded from the
profile directory.

```lua
preferences.load(pkg, file, defaults)
```

**Parameters**

- `pkg` (`string|nil`) - The package name. (Optional. Default is nil.)

- `file` (`string`) - The file name.

- `defaults` (`table`) - A table of default values for those which are missing.


**Returns**

`table` - The loaded preferences.

**Examples**

```lua
-- Load preferences from the "my_package" package
preferences.load_prefs("my_package", "settings.json", {
  default_value = 1,
  another_value = "hello"
})
```

## preferences.save

Saves preferences to a file. If a package name is provided, it will be
used to construct the path. Otherwise, the file will be saved to the
profile directory.

```lua
preferences.save(pkg, file, prefs)
```

**Parameters**

- `pkg` (`string|nil`) - The package name. (Optional. Default is nil.)

- `file` (`string`) - The file name.

- `prefs` (`table`) - The preferences to save.


**Examples**

```lua
preferences.save_prefs("my_package", "settings.json", {
  default_value = 1,
  another_value = "hello"
})
```

