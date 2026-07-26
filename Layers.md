> *Written for version: **Beta 4.12.0***

**Layers** allow changing the drawing order of various graphical elements (such as sprites and text) without worrying about the order of the draw calls.

# Defining layers

To use the layers, a layer file needs to exist somewhere in the game files. This file must be formatted like so:

```json
{
    "$schema": "../../../schemas/config/layers.json",
    "layers": [
        "Background",
        "Shadows",
        "Objects",
        "UI"
    ]
}
```

The `layers` field defines a list of layers which will be available in your game. You can have as many or as little layers as you need, as long as each layer has a unique name.

> [!important]
> Layers are drawn in order of their appearance in the file, which means that **layers that are lower in the file will show up above the layers that are specified earlier.**

For the game to know where the layer list file is located, you need to specify it in the main `config.json` file of the game, in the `layers` field:
```json
{
    "$schema": "../../schemas/game.json",
    ...
    "layers": "config/layers.json",
    ...
}
```

# Using layers

**Renderer** is the class which is responsible for utilizing layers. It accumulates requests to draw objects on different layers, and at the end of the drawing process, reorders them to obey the specified layer order and draws everything on the screen.
Due to this fact, **all rendering requests must be passed through the Renderer, instead of using the `love.graphics.*` functions.**

Let's start with a simple example. We want to draw some text on the `UI` layer. The way we would normally do it looks like this:
```lua
love.graphics.setFont(_MyFont)
love.graphics.setColor(1, 0.5, 0) -- Set an orange color
love.graphics.print("Hello World!", 100, 100)
```

Note that the above example does not include setting the layer, because that functionality does not exist in LOVE2D.

Using a Renderer, we can transform the above calls to the following:
```lua
_Renderer:setLayer("UI")
_Renderer:setFont(_MyFont)
_Renderer:setColorRGB(1, 0.5, 0)
_Renderer:drawText("Hello World!", 100, 100)
```

As you can see, the code looks similar, and while some function names are changed to be more coherent, the parameter order itself doesn't change.

Stencils, scissors - WIP. In the meantime, you can look into `src/Renderer.lua` and check the source code yourself, alongside with some nice comments for each function ^^

# Render Priorities

While layers are the primary way to order the objects, you can still manipulate the drawing order within each layer by setting a **render priority**. This is a number which defaults to `0` and can be set to any other number, including negative numbers and fractions.
The objects with a higher render priority will be rendered in front of the objects with a lower priority.

Use `_Renderer:setPriority()` to change the current rendering priority.

> [!tip]
> Use this feature as a last resort option. You should still use layers whenever possible.

# Debug Layer

While to draw all game elements you will need to use the Renderer, using the `love.graphics.*` functions is still not pointless. Any calls to these functions will draw elements on a special *debug layer*, which is actually handled by the **Display** class and unavailable from within the Renderer.
Anything on this layer will be drawn above everything else, making sure you can actually see the debug output. This is very handy for debugging!