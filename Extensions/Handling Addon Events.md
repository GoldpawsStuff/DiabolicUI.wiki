DiabolicUI2 fires off callbacks to its environment whenever something of note has happened. Your own modules and addons can listen for these callback events, and react to them.

You can also fire off your own custom ones with the `Fire` method, allowing your own extensions to send messages to the environment that other extensions or even the UI itself can listen for an react to.

## DiabolicUI2.RegisterCallback(self, eventname, method)

```Lua
-- @param self
--     <table> your addon or module object
-- @param eventname
--     <string> the name of the callback event to listen for
-- @param method
--     <string, function>
--         if string, will call self["method"](self, eventname, ...)
--         if function, will call method(eventname, ...) with no self passed
--
-- @usage
local MyModule = DiabolicUI2:NewModule("MyModule")
MyModule.OnInitialize = function(self)
    DiabolicUI2.RegisterCallback(self, "MyEvent", "MyEventHandler")
end

MyModule.MyEventHandler = function(self, event, ...)
    if (event == "MyEvent") then
        -- Do something
    end
end
```

## DiabolicUI2.UnregisterCallback(self, eventname)

```Lua
-- @param self
--     <table> your addon or module object
-- @param eventname
--     <string> the name of the callback event to stop listening for
--
-- @usage
local MyModule = DiabolicUI2:NewModule("MyModule")
MyModule.OnInitialize = function(self)
    DiabolicUI2.UnregisterCallback(self, "MyEvent")
end
```

## DiabolicUI2:Fire(eventname, ...)
Please note that we're calling this as a method of DiabolicUI2, not as a standalone function as the methods above. The difference being you're using a colon instead of a dot between DiabolicUI2 and the method name.

This is done because the `self` argument in this proxy method is actually ignored, and the DiabolicUI2 object always inserted instead. This is done to ensure the message goes out to all the registered DiabolicUI2 submodules, and not just fire within the module calling it.

```Lua
-- @param eventname
--     <string> the name of the callback event to stop listening for
-- @param ...
--     <number,string,table,nil> Any list of parameters passed as the event payload
--
-- @usage
local MyModule = DiabolicUI2:NewModule("MyModule")
MyModule.OnInitialize = function(self)
    DiabolicUI2:Fire("MyEvent")
end
```
