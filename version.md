# version

## glu.version:compare

```lua
glu.version:compare(version1, version2)
```

Parameters:

- `version1`: The first version string. (Required)
- `version2`: The second version string. (Required)

Returns:

- `number`: 1 if version1 is greater than version2, -1 if version1 is less than version2, and 0 if they are the same.

Compares two version strings.

Example:

```lua
local result = glu.version:compare("1.0.0", "1.0.1")
```

Returns:

```lua
-1
```
