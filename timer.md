# timer

## glu.timer.multi

```lua
glu.timer.multi(name, def, delay)
```

Parameters:

- `name`: The name of the multi timer. (Required)
- `def`: The definition of the multi timer. (Required)
- `delay`: The delay between each timer. (Optional)

Returns:

- `true` if the multi timer was created, errors out if not.

Creates nested timers and returns true if successful.

Example:

```lua
-- This will print the greetings with a delay of 1 second between each greeting
-- message.
glu.timer.multi("Greetings", {
  { func = function() echo("hi\n") end },
  { func = function() echo("there\n") end },
  { func = function() echo("you\n") end },
  { func = function() echo("amazing\n") end },
  { func = function() echo("developer\n") end },
}, 1)

-- This will print the greetings with an increasing delay with every greeting
-- message.
glu.timer.multi("Greetings 2", {
  { delay = 1, func = function() echo("hi\n") end },
  { delay = 2, func = function() echo("there\n") end },
  { delay = 3, func = function() echo("you\n") end },
  { delay = 4, func = function() echo("amazing\n") end },
  { delay = 5, func = function() echo("developer\n") end },
})

```

Returns:

```lua
true
```

## glu.timer.kill_multi

```lua
glu.timer.kill_multi(name)
```

Parameters:

- `name`: The name of the multi timer. (Required)

Returns:

- `true` if the multi timer was killed, `nil` if it doesn't exist.

Kills a multi timer.

Example:

```lua
glu.timer.kill_multi("Greetings")
glu.timer.kill_multi("Greetings 2")
```

Returns:

```lua
true
```
