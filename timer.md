# timer

## timer.kill_multi

Kills a multi timer by name.

```lua
timer.kill_multi(name)
```

**Parameters**

- `name` (`string`) - The name of the multi timer.


**Returns**

`boolean|nil` - True if the multi timer was killed, nil if it doesn't exist.

**Examples**

```lua
timer.kill_multi("Greetings")
```

## timer.multi

Creates nested timers and returns true if successful.


```lua
timer.multi(name, def, delay)
```

**Parameters**

- `name` (`string`) - The name of the multi timer.

- `def` (`table`) - The definition of the multi timer.

- `delay` (`number`) - The delay between each timer.


**Returns**

`boolean` - True if the multi timer was created, errors out if not.

**Examples**

```lua
-- At intervals of 5 seconds, print "hi", "there", "you", "amazing", and
-- "developer"
timer.multi("Greetings", {
  { func = function() echo("hi\n") end },
  { func = function() echo("there\n") end },
  { func = function() echo("you\n") end },
  { func = function() echo("amazing\n") end },
  { func = function() echo("developer\n") end },
}, 5)
```

```lua
-- After 1s, print "hi", after 3s, print "there", after 6s, print "you",
-- after 10s, print "amazing", and after 15s, print "developer"
timer.multi("Greetings", {
  { delay = 1, func = function() echo("hi\n") end },
  { delay = 2, func = function() echo("there\n") end },
  { delay = 3, func = function() echo("you\n") end },
  { delay = 4, func = function() echo("amazing\n") end },
  { delay = 5, func = function() echo("developer\n") end },
})
```

