# FuncClass

## func.delay

Delays the execution of a function.

**Parameters**

- `func` (`function`) - The function to delay.
- `delay` (`number`) - The delay in seconds.

**Examples**

```lua
func.delay(function() print("Hello, world!") end, 1)
```

## func.repeater

Repeats a function a given number of times.

**Parameters**

- `func` (`function`) - The function to repeat.
- `interval` (`number?`) - The interval between repetitions (Optional. Default is 1).
- `times` (`number?`) - The number of times to repeat the function (Optional. Default is 1).

**Examples**

```lua
func.repeater(function() print("Hello, world!") end, 1, 3)
```

## func.wrap

Wraps a function in another function.


**Parameters**

- `func` (`function`) - The function to wrap.
- `wrapper` (`function`) - The wrapper function.

**Examples**

```lua
local becho = func.wrap(cecho, function(func, text)
 func("<b>{text}</b>")
end)

becho("Hello, world!")
-- <b>Hello, world!</b>
```

