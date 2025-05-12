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

> ***UI layouts use a separate legacy system and are not considered resources.***

## Anonymous resources

Sometimes it is inefficient to create a separate file for a resource which requires some data from another field.
In such cases, one can specify a resource inside another one simply by specifying its data. The `$schema` field is not needed in such cases.

Anonymous resources **do not** have any way to refer to them, which makes them usable only if they are only ever going to be used by their parent resources.

Also, some resources cannot be inlined due to issues when resolving a resource from a saved game:
- **Collectibles**
- **Projectiles**

Saving the game with these entities inlined will cause a crash, because anonymous resources do not have any reference path, which is necessary to store information about which particular Collectible/Projectile the entity was an instance of.

> ***Right now, schemas for some resource types do not support inlining one resource inside another one. This will be fixed soon.***

## Resource aliases

> ***This feature is not yet available in the latest release of OpenSMCE.***

Starting from Beta 4.11.0, you can define resource aliases. They can be used to enable specifying a resource with a name, rather than its full path.

In order to create a resource alias, simply add an `_alias` field to the resource file.
The alias can be any string or integer value.
For example, instead of referring to a Sphere resource by `"spheres/blue.json"` you can refer to it as `1` if you add the following field to the `spheres/blue.json` file:
```
"_alias": 1
```

Each alias can be used only once per resource type. If the same alias is used twice with the same resource type, the game will throw an error during the loading process.
Aliased resources can be still referred to by their full paths, but it is preferred to always use either an alias or the full path for consistency.
When a reference to a resource is saved, it will always prefer an alias, if one is provided.

> ***Anonymous resources cannot be aliased!***