# dependency

## dependency:is_installed

Checks if a package is installed. Returns true if it is, false otherwise.

```lua
dependency:is_installed(pkg)
```

**Parameters**

- `pkg` (`string`) - The package name.


**Returns**

`boolean` - Whether the package is installed.

**Examples**

```lua
dependency:is_installed("generic_mapper")
-- true
```

## dependency:load_dependencies

Downloads and installs a list of dependencies.

All dependencies are queued and processed in order.

Dependencies are expected to be in the format:
```lua
{
  {
    name = "package_name_1",
    url = "http://example.com/package_1.mpackage"
  },
  {
    name = "package_name_2",
    url = "http://example.com/package_2.mpackage"
  },
  ...
}
```

If the callback function is provided, it will be called with two
arguments: a boolean indicating whether the dependencies were installed,
and an error message if there was an error.

```lua
dependency:load_dependencies(pkg, dependencies, cb)
```

**Parameters**

- `pkg` (`string`) - The package name.

- `dependencies` (`table`) - The dependencies.

- `cb` (`function`) - The callback function (Optional).


## dependency:load_dependency

Downloads and installs a dependency if it is not already installed.

Packages are expected to be in the format:
```lua
{
  name = "package_name",
  url = "http://example.com/package.mpackage"
}
```

If the callback function is provided, it will be called with two
arguments: a boolean indicating whether the dependency was installed, and
an error message if there was an error.

```lua
dependency:load_dependency(dependency, cb)
```

**Parameters**

- `dependency` (`table`) - The dependency.

- `cb` (`function`) - The callback function (Optional).


