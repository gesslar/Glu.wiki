# timer

## timer:kill_multi

Kills a multi timer

```lua
timer:kill_multi(name)
```

**Parameters**

- `name` (`string`) - The name of the multi timer.


**Returns**

`boolean|nil` - True if the multi timer was killed, nil if it doesn't exist.

**Examples**

glu.timer.kill_multi("Greetings")

## timer:multi

Creates nested timers and returns true if successful.

```lua
timer:multi(name, def, delay)
```

**Parameters**

- `name` (`string`) - The name of the multi timer.

- `def` (`table`) - The definition of the multi timer.

- `delay` (`number`) - The delay between each timer.


**Returns**

`boolean` - True if the multi timer was created, errors out if not.

**Examples**

glu.timer.multi("Greetings", {
{ func = function() echo("hi\n") end },
{ func = function() echo("there\n") end },
{ func = function() echo("you\n") end },
{ func = function() echo("amazing\n") end },
{ func = function() echo("developer\n") end },
})

