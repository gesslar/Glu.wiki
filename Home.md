# Glu
A modular utility library for Mudlet that emphasizes clean module interaction and easy extensibility.

## Core Modules
- **colour**: Colour operations
- **date**: Time and date operations
- **dependency**: Dependency management
- **fd**: File and directory operations
- **http**: Download management and HTTP handling
- **number**: Number utilities
- **preferences**: Preferences management (loading and saving)
- **queue**: Queue management and processing
- **regex**: Module with static properties of regular expressions
- **same**: Operations for testing equality
- **string**: String operations
- **table**: Enhanced table operations
- **test**: Unit testing framework
- **timer**: Timer operations
- **url**: URL parsing and manipulation
- **util**: General utilities
- **valid**: Input validation
- **version**: Version comparison

## Using Glu

### Installation

#### As a standalone package

Package developers may require Glu to be installed as package and then depend
upon it for their own package. To install Glu as a package, use the following
command in the Mudlet console:

```lua
lua installPackage("https://github.com/gesslar/Glu/releases/latest/download/Glu.mpackage")
```

#### Including in your package

For package developers using muddler, you can include the Glu source files as a
subdirectory of your resources directory, for example `src/resources/glu`.

### Basic Usage

```lua

#### As a standalone package

```lua
local MyModuleTable.glu = MyModuleTable.glu or
  Glu.new("MyPackageName")
```

#### Including in your package

```lua
-- In your package's init script
local package_name = "__PKGNAME__"
local glu_dir = "Glu"
_G[package_name] = _G[package_name] or
  require("__PKGNAME__/"..glu_dir.."/glu"). -- Load Glu from path relative to your
                                            -- package's root
  new(package_name, glu_dir)                -- Instantiate Glu with your package name
                                            -- and the directory name where the modules
                                            -- are located. If omitted, the default
                                            -- is "Glu"

-- Time formatting
local hours, minutes, seconds = glu.date.shms(3665)  -- "01", "01", "05"
local formatted = glu.date.shms(3665, true)          -- "1h 1m 5s"

-- Table operations
local result = glu.table.includes({1,2,3}, 2)      -- true
local values = glu.table.values({a=1, b=2})        -- {1,2}

-- File operations
glu.fd.write_file("test.txt", "Hello World")
local content = glu.fd.read_file("test.txt")
```

## Developing for Glu

### Creating a Module
```lua
local script_name = "my_module"
local class_name = script_name:title() .. "Class"
local deps = { "table", "valid" }

local mod = GluClass.create_class(class_name, nil, script_name, {
  type = script_name,
  dependencies = deps,
})

-- Add methods to your module
mod.add_two_numbers = function(___, arg1, arg2)
  -- Validate inputs using the anchor
  ___.valid.type(arg1, "number", 1, false)
  ___.valid.type(arg2, "number", 2, false)

  -- Use other modules through the anchor
  return ___.number.sum(arg1, arg2)
end

mod.get_script_name = function(____)
  -- Access other modules through the anchor
  return ___.string.capitalize(self.script_name)
end

-- Register with Glu
raiseEvent("glu_module_loaded", script_name, mod)
return mod
```

Using your new module

```lua
local result = glu.my_module.add_two_numbers(1, 2)
local script_name = glu.my_module:get_script_name()
```

### The Anchor System

The anchor (`___`) provides easy access to all Glu modules without deep
chaining. Every module method receives the anchor as its first parameter,
giving access to all other modules:

```lua
mod.complex_operation = function(___, input)
  -- Access any module through the anchor
  if ___.table.includes(input, "test") then
    return ___.date.shms(___.number.round(input[1]))
  end
end
```

If you are using the `:` syntax, the anchor is passed as the second parameter,
and the implied `self` is the first:

```lua

mod.default_value = 10

mod.complex_operation = function(____, num1, num2)
  ___.valid.type(num1, "number", 1, false) -- Mandatory
  ___.valid.type(num2, "number", 2, true)  -- Optional

  num2 = num2 or self.default_value

  -- Access any module through the anchor
  return ___.number.round(num1/num2, 2)
end

local result = glu.my_module:complex_operation(10)
```

### Dependencies

Declare module dependencies in the deps table. Glu ensures dependencies are
available before module initialization:

```lua
local deps = { "table", "valid", "number" }
```

### Best Practices
- Use the anchor (`___`) for cross-module access
- Declare all dependencies
- Keep methods focused and pure
- Use validation for method inputs
- Follow the established module pattern
- Add documentation for all methods

## License
IDGAF
