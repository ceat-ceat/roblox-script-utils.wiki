theres no much to this one so im gonna make it quick
# Setup
you first run
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/ceat-ceat/stuff/main/fake%20bindable"))()
```
to setup `_G.FakeBindable`

you then use `_G.FakeBindable.new()` to create a [`Fake BindableEvent`](https://github.com/ceat-ceat/roblox-script-utils/wiki/Fake-Bindable#fake-bindableevent) and from there you can use it as normal

# _**_G.FakeBindable**_
## Functions
### [`Fake BindableEvent`](https://github.com/ceat-ceat/roblox-script-utils/wiki/Fake-Bindable#fake-bindableevent) _G.FakeBindable.new()
retuns a new [`Fake BindableEvent`](https://github.com/ceat-ceat/roblox-script-utils/wiki/Fake-Bindable#fake-bindableevent)

# _**Fake BindableEvent**_
## Functions
### `void` Fire(`tuple` Arguments)
fires the [`Fake BindableEvent`](https://github.com/ceat-ceat/roblox-script-utils/wiki/Fake-Bindable#fake-bindableevent) and passes the given arguments

## Events
### [`RBXScriptSignal`](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) Event (`tuple` Arguments)