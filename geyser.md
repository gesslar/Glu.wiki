# geyser

## geyser:delete

Deletes (recycles) a Geyser object.

```lua
geyser:delete(geyser)
```

**Parameters**

- `geyser` (`table`) - The Geyser object to delete/recycle.


**Examples**

```lua
--- Hides and resets the label to its default state, adding it to the
--- recycle bin to be reused later upon need.
geyser:delete(myLabel)
```

## geyser:new

Creates or recycles a Geyser object.

```lua
geyser:new(geyserType, opts)
```

**Parameters**

- `geyserType` (`table`) - The Geyser type to create.

- `opts` (`table`) - The options to pass to the Geyser constructor.


**Returns**

`table` - The new or recycled Geyser object.

**Examples**

```lua
--- Create a new label or recycle an existing one
local myLabel = geyser:new(Geyser.Label, {
  message = "Hello, world!"
}, myGuiContainer)
```

