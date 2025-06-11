> *Written for version: **Beta 4.11.0 - Dev***

Resources are units of data which usually take a form of files, but can also be embedded within one another.

When any game is loaded, OpenSMCE scans the game folder for resources. All found resources are stored and can be used by the engine.

## Adding a resource

In order to add a resource, you need to create a new file anywhere in the game's directory.
Certain resource types must follow the following file extensions:
  - **Images**: `.png`
  - **Sounds**: `.ogg`, `.mp3` or `.wav`
  - **Font Files**: `.ttf`

All other resources must be JSON files with a `.json` extension.

Because there are so many different resource types with the `.json` extension, there is a discrimination mechanism which tells them apart.
**All JSON files must contain the `$schema` field.** That field must point to a valid schema file, which is available in the `schemas` directory in the main game folder. This directory is available both in the source code as well as included in all OpenSMCE releases.
The game scans the `$schema` field and assumes the resource type to be the same as the corresponding schema file.

It is recommended, but optional, to use Visual Studio Code and open the game directory as a workspace for easier resource manipulation. The schemas provide the only up-to-date version of documentation and, combined with other features of VS Code, allow for much smoother and better editing experience.

When defined correctly, the game will automatically load the corresponding resource. If it has been loaded correctly, you should see a line in the console like this:
```
[ LOG ]   [ResourceManager2] spheres/sphere_2.json (Sphere) OK!
```

Where the resource is located doesn't matter for the most part. However, there are a few restrictions:
- The `maps` directory is not scanned, because its subfolders are hardcoded to load only when their corresponding maps are loaded.
- **Spheres** must be contained directly in the `spheres` directory and their name must follow the pattern `sphere_X.json`, where `X` is the integer sphere ID used throughout the game.
- **Levels** must be contained directly in the `config/levels` directory and their name must follow the pattern `level_X.json`, where `X` is the integer level ID used throughout the game.
- **Color Generators** must be contained directly in the `config/color_generators` directory.

> [!NOTE]
> ***UI layouts use a separate legacy system and are not considered resources.***

## Anonymous resources

Sometimes it is inefficient to create a separate file for a resource which requires some data from another field.
In such cases, one can specify a resource inside another one simply by specifying its data. The `$schema` field is not needed in such cases.

Anonymous resources **do not** have any way to refer to them, which makes them usable only if they are only ever going to be used by their parent resources.

Also, some resources cannot be inlined due to issues when resolving a resource from a saved game:
- **Collectibles**
- **Projectiles**

Saving the game with these entities inlined will cause a crash, because anonymous resources do not have any reference path, which is necessary to store information about which particular Collectible/Projectile the entity was an instance of.

> [!WARNING]
> ***Resource inlining is not yet supported by some schemas. As a result, in some cases, the editor will show a warning even if the inlined resource is configured correctly. This behavior will be fixed at some point.***

## Resource overlays

> [!NOTE]
> ***This feature is scheduled to release in Beta 4.11.0. It is currently not available in the newest release, but it's available in the source code.***

Suppose you want to define a bunch of resources which are very similar to each other, for example:
```json
{
    "$schema": "../../../schemas/MyResource.json",
    "first": "This is the first parameter",
    "second": "This is the second parameter",
    "third": "This is the third parameter",
    "fourth": "This is the fourth parameter",
    "fifth": "This is the fifth parameter",
    "custom": "This is a Gem!"
}
```
and
```json
{
    "$schema": "../../../schemas/MyResource.json",
    "first": "This is the first parameter",
    "second": "This is the second parameter",
    "third": "This is the third parameter",
    "fourth": "This is the fourth parameter",
    "fifth": "This is the fifth parameter",
    "custom": "This is a Coin!"
}
```
Managing these can be tricky, especially if you have a lot of them and need to change some values in all of these files. That can prove to be a nightmare.

In order to fix this problem, any resource can be extended.
First, create a base resource to extend, for example `resources/base.json`:
```json
{
    "$schema": "../../../schemas/MyResource.json",
    "first": "This is the first parameter",
    "second": "This is the second parameter",
    "third": "This is the third parameter",
    "fourth": "This is the fourth parameter",
    "fifth": "This is the fifth parameter",
    "custom": "This is an undefined resource!"
}
```
Next, specify an `_extends` field in all of your resources, which will turn them into Resource Overlays:
```json
{
    "$schema": "../../../schemas/MyResource.json",
    "_extends": "resources/base.json",
    "custom": "This is a Gem!"
}
```
```json
{
    "$schema": "../../../schemas/MyResource.json",
    "_extends": "resources/base.json",
    "custom": "This is a Coin!"
}
```
The Resource Manager will automatically combine the resources together and generate a full Class Config object which can be used by the game code as usual.

All fields in Resource Overlays are optional, even if they would normally be required.
However, the base resource must be a valid resource, which means that all required fields must be present, even if they will always end up being overwritten.

Resource Overlays can only overwrite fields, and cannot alter their contents. They cannot add or remove items from arrays, nor can they add or remove fields from objects.

Resource Overlays can extend other Resource Overlays, creating a dependency chain.

> [!WARNING]
> ***Resource overlays are not yet supported by schemas. The editor will display a warning when the `_extends` field is specified, and will not let you omit any required fields.***