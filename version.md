# version

## version:compare

Compares two version strings. They can be a number, or a string. If a
string, then it can be a string representation of a number or a semver
string.


```lua
version:compare(version1, version2)
```

**Parameters**

- `version1` (`string|number`) - The first version string or number.

- `version2` (`string|number`) - The second version string or number.


**Returns**

`number` - 1 if version1 is greater than version2, -1 if version1 is less than version2, and 0 if they are the same.

**Examples**

```lua
version:compare("1.0.0", "2.0.0")
-- -1
```

