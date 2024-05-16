**Here be dragons! This is a rough draft of features that will come in the next versions of OpenSMCE.**

## Overview
The config classes have a whole folder allocated to them, which is located in `src/Configs`.
The Resource Manager is using them to construct resources which are then used by the engine code.
In order to accomplish this, the following things are performed:
- `Color`s and `Vector2`s are automatically converted into `Color` and `Vector2` objects, respectively.
- Expressions are parsed and constructed, ready to be evaluated.
- Resource references are automatically resolved, and replaced with a resource taken from ResourceManager. Resource chain-loading is allowed.

Config Classes act as an interface between raw JSON files and game objects themselves. They serve three major purposes:
- They act as a resource resolver and loader, so that the processed data is ready to be used by game classes.
- They act as a backwards compatibility layer, so that games can be run on newer engine versions despite the differences in file format.
- They act as a data validator, rejecting wrong input and reporting errors to the user.

## Examples

### Starting example
Let's say that you have the following file:
```json
{
    "$schema": ...,
    "a": 5.5,
    "b": "Hello World!",
    "c": 2
}
```
The schema defines three fields for this structure, `a` which is a number, `b` which is a string, and an optional `c` field which is an integer (default value `0`).

In order to ease the resource loading, each Config Class should include this line:

```lua
local utils = require("src.Configs.utils")
```

The config class constructor in this example would look like this:
```lua
function SomeResConfig:new(path, data)
    self.a = utils.parseNumber(path, data.a)
    self.b = utils.parseString(path, data.b)
    self.c = utils.parseIntegerOpt(path, data.c, 0)
end
```

For all possible types, there exists a `parse*` function which expects a required value and throws an error if it's not found, and a `parse*Opt` function which uses a default value (the default value might not exist, in that case `nil` is returned).

### Backward compatibility 
Let's now imagine that we've decided to rename the `a` field to `num`, like so:
```json
{
    "$schema": ...,
    "num": 5.5,
    "b": "Hello World!",
    "c": 2
}
```

We want the game to support both `num` and `a` as valid fields (for backwards compatibility).
Let's assume that we've already renamed `a` to `num` everywhere else in the code. What we need to do is to add backwards compatibility code *before* parsing the data:
```lua
function SomeResConfig:new(path, data)
    data.num = data.num or data.a

    self.num = utils.parseNumber(path, data.num)
    self.b = utils.parseString(path, data.b)
    self.c = utils.parseIntegerOpt(path, data.c, 0)
end
```

The parsing section (lines starting with `self.`) should remain as clean as possible.

### Virtual resources
There may be circumstances where a new resource type is added and is required for the game to work.
In order to maintain compatibility in this case, we need to create **virtual resources**.
They are resources which are also manifested by the Config Classes, but are not registered in the Resource Manager and only live in the parent Config Class. This means that you can't access them anywhere else but from that parent Config Class.

The plan is to... well, make any resource be able to be defined inline, which will create an anonymous/virtual resource. These resources cannot be accessed from the Resource Manager.

... TBD ...