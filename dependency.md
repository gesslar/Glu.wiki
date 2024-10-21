# dependency

## glu.dependency:load_dependency

```lua
glu.dependency:load_dependency(pkg, dependency)
```

Parameters:

- `pkg`: The name of the package that is installing the dependency. (Required)
- `dependency`: The dependency. (Required)

Loads a dependency. Given a table with a `name` and `url` key, it will check
if the dependency is installed. If not, it will install the dependency.

Example:

```lua
glu.dependency:load_dependency("my_package", {
  name = "My Dependency",
  url = "https://example.com/my_dependency.mpackage",
})
```

## glu.dependency:load_dependencies

```lua
glu.dependency:load_dependencies(pkg, dependencies)
```

Parameters:

- `pkg`: The name of the package that is installing the dependencies. (Required)
- `dependencies`: The dependencies. (Required)

Loads dependencies. Given a table that is an array of tables, each with a `name`
and `url` key, it will check if each dependency is installed. If not, it will
install it.

Example:

```lua
glu.dependency:load_dependencies("My Package 1  ", {
  {
    name = "My Dependency 1",
    url = "https://example.com/my_dependency_1.mpackage",
  },
  {
    name = "My Dependency 2",
    url = "https://example.com/my_dependency_2.mpackage",
  },
})
```
