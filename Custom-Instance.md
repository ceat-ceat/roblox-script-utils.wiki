The custom instance script is a script that allows you to make custom instances. Pretty self-explanatory. The script provides you with a function that takes in a ClassName `string`, a properties `table` with customizability, an events `table` that is used as instance events, and a functions `table` that defines what functions the instance holds.

# Setup
To first get the script running first, you want to run the following
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/ceat-ceat/roblox-script-utils/main/fakebindable.lua"))()
```
This will assign a function to _G.BaseInstance where you can make your own instances
# _G.BaseInstance
## Functions
### `Custom Instance` **_G.BaseInstance.new(ClassName `string` ,Properties `table`, Events `table`, Functions `table`)**
Returns a custom instance with the given, properties, events, and table. The "Name" property is set to the given ClassName as default and the custom instance is given a "Changed" event by default.

#### Properties Table Layout
```lua
{
  {
    ReadOnly = false,
    Value = 2,
    Filter = function(newvalue)
      assert(tostring(newvalue))
        return newvalue
      end
    }
}
```

```lua
local new = _G.BaseInstance.new("deez",{},{},{})
Value
```
wip