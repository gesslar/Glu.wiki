# queue

## queue.get

Retrieves a queue object by its identifier. If no queue is found, nil is
returned, otherwise the queue object is returned.


```lua
queue.get(id)
```

**Parameters**

- `id` (`string`) - The identifier of the queue to retrieve


**Returns**

`table|nil` - The queue object or nil if not found

## queue.new

Instantiates a new queue object and adds it to the list of queues.
The object will contain a property that is the ID may be used to
manipulate the queue. The same functionality to manipulate the queue
is available both through the queue object and the functions from
this module. The ID is in the form of a v4 UUID.



```lua
queue.new(funcs)
```

**Parameters**

- `funcs` (`table`) - A table of functions to be added to the queue


**Returns**

`table` - The new queue object

**Examples**

```lua
local queue = queue.new(parent).new({})
```

## queue.push

Add a function to the end of a queue by its identifier.


```lua
queue.push(id, f)
```

**Parameters**

- `id` (`string`) - The identifier of the queue to add the function to

- `f` (`function`) - The function to add to the queue


**Examples**

```lua
queue:push("2ce02d6a-36a8-45ab-a78e-7f909427e1d1",
  function() print("Hello, world!")
end)
```

