# func

## func:repeater

Repeats a function at a given interval for a specified number of times.


```lua
func:repeater(func, interval, times)
```

**Parameters**

- `func` (`function`) - The function to repeat.

- `interval` (`number`) - The interval between each repetition. (Optional. Default is 1.)

- `times` (`number`) - The number of times to repeat the function. (Optional. Default is 1.)


**Examples**

```lua
local i = 10
local repeater = function:repeater(function()
  i = i + 1
  print(i)
end, 1, 5)
```

## func:wrap

Wraps a function with another function. Assigned to a variable, the
wrapper can be called directly and performs the wrapped function.
This is useful making custom functions that perform certain actions
in a consistent way.


```lua
func:wrap(func, wrapper)
```

**Parameters**

- `func` (`function`) - The function to wrap.

- `wrapper` (`function`) - The wrapper function.


**Returns**

`function` - A new function that wraps the original function.

**Examples**

```lua
local becho = function:wrap(cecho, function(func, text)
  func("<b>{text}</b>")
end)

becho("Hello, world!")
-- <b>Hello, world!</b>
```

