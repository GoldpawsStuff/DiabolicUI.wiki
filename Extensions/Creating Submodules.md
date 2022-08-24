DiabolicUI2 uses Ace3 for most of its framework. The main addon object of DiabolicUI2 is available as a global. This means that your external plugin can by setting DiabolicUI2 as a dependency both register itself as a submodule of DiabolicUI2 as well as getting access to DiabolicUI2's own modules.

## DiabolicUI2:GetModule(name[, silent])

```Lua
-- @param name
--     <string> the unique name of the module you are asking for
-- @param silent
--     <boolean> if true, the module is optional, silently return nil if its not found (optional)
--
-- @usage
-- Retrieve a module
local MyModule = DiabolicUI2:GetModule("MyModule", true)
if (MyModule) then
    -- Do something.
end
```

## DiabolicUI2:NewModule(name[, prototype|lib[, lib, ...]])

```Lua
-- @param name
--     <string> the unique name of the module you are creating
-- @param prototype
--     <table> object to derive this module from, methods and values from this table will be mixed into the module (optional)
-- @param lib
--     <string> list of libraries to embed into the addon
--
-- @usage
-- Create a module
local MyModule = DiabolicUI2:NewModule("MyModule", "LibMoreEvents-1.0")
MyModule.OnInitialize = function(self)
    -- Runs on startup.
end
MyModule.OnEnable = function(self)
    -- Runs on module enabling.
end
```
