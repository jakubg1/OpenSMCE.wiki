This article will show how the Resource Manager works and how to use it in the code.

**Warning! This page shows the new resource management system introduced in Beta 4.8.0. Earlier versions had a different resource management system, with configuration files being handled by ConfigManager. That system will not be covered here.**

# Fundamentals
Let's start with establishing a few key components which are present in the Resource Manager.

## Resource paths
All resources can be referenced with an **absolute path** - that's the path to the file starting from the root game directory, including the extension.
That's the most usual way of referencing all the resources in the game. For example:
```
sprites/game/ball_1.json
```
is a reference to a sprite laying exactly there.

However, this is not the way you should refer to map resources - while it works, there is another way to access them:
```
Map1:flame.json
```
will access the resource located at `maps/Map1/flame.json`.

For convenience, in the map directory, you can refer to resources inside of it by omitting the map name, internally called a *namespace*:
```
:flame.png
```

## Resource loading
There are a few ways to trigger loading the resource:
- You can use the `ResourceManager:get*(...)` API functions to grab a resource from anywhere in the game. If that resource isn't already loaded, it will be immediately loaded at that moment. This is used for example in the game's loading screen.
- When the loading screen shows up, the UI script (ui/script.lua) is supposed to call the `f.loadMain()` function from the UI Manager API, which will in turn call `Game:loadMain()` and that will call `ResourceManager:scanResources()`. This function loads all resources from all game's folders, with the exclusion of the `maps` and `config` directories.

... To be continued ...