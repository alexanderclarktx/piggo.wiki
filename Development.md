### styling rules

```
indentation is 4 spaces
```

### OO in Lua
Lua has no built in inheritance model, but there are a few ways it can be emulated

I've decided against using an OOP library -- instead I use these patterns

#### classes
classes (files which create instance objects)

```lua
local MyClass = {} -- this class is a table

local update, draw -- locally scoped methods (later attached to instance)

local a = "a" -- locally scoped variable (later attached to instance)

function MyClass.new(constructorArg)
    return {
        constructorArg = constructorArg, -- attach constructor argument to the instance
        update = update, draw = draw, -- attach instance methods
        varA = "a", varNil = nil, -- attach member variables
    }
end

function update(self, dt) end -- called like: myClass:update(dt)

function draw(self) end -- called like: myClass:draw()

return MyClass -- export class table, only callable method is MyClass.new
```
