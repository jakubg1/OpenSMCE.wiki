The OpenSMCE engine consists of a few dozen different resource types.
Most of them are resources which are defined as JSON files with specific structure. We will call them JSON resources, or just resources for the sake of this guide. Other resource types are not covered here.

Here's how to register a new resource type:

## 0. Preamble
Every JSON resource type has a structure all resources must follow. In order to accomplish this, a few systems are in place:
- **JSON schemas** allow Visual Studio Code to know the file structure and both help point out mistakes and suggest the available fields alongside with descriptions.
- **Class Configs** are pseudo-interfaces generated for each resource type. They have three purposes:
  1. Store data in the form that is pre-processed (by means such as resolving resource references, constructing Vector2 objects, and so on).
  2. Let Visual Studio Code and its plugins exactly know the variable types, including whether they are optional or not.
  3. Provide backwards compatibility for all future versions of the engine (starting from Beta 5.0.0).

Because making each of these separately would not be efficient, a DocLang format has been created, which stores the data structures in a very neat, readable and compact way. Alongside with a Python script which parses and converts that format into two aforementioned systems, this makes a semi-complete package, as there are more systems which need to be adjusted manually yadda yadda. Let's just get into it.

## 1. Define the structure
In the `doc/game/data` directory, create a new `.docl` file containing the data structure for the new resource type. You can find more information about the file syntax [here](The-Doc-Language#doc-language-files) or browse the existing files.

## 2. Convert the files
Next, open your command line. Navigate to `doc/game/` and then launch the Python script `generate.py` (yes, you need Python 3) with the `-a` argument.

While the schemas will be dropped in-place, Config Classes are not (this will be the behavior for a while).

In order to deploy the Config Classes, you need to generate them first by launching `generate.py -c`. This will regenerate all Config Classes and place them in the `doc/game/out_lua` directory.
Then, you need to manually move the corresponding Config Class into the `src/Configs` directory.

When you update your resource, schemas and Config Classes will be dropped in-place whenever you launch `generate.py -a`.

## 3. Hook the type up
This is the tricky part. You still need to write quite a few lines by hand.

In `src/Configs/utils.lua`:
1. Add an import: `local YourTypeConfig = require("src.Configs.YourType")`
2. Add resource getters - for mandatory and optional versions:
  ```
---@return YourTypeConfig
function utils.parseYourTypeConfig(data, path, field)
	return parseClassConfig(data, path, field, "Your Type", _Game.resourceManager.getYourTypeConfig, YourTypeConfig)
end

---@return YourTypeConfig?
function utils.parseYourTypeConfigOpt(data, path, field)
	return parseClassConfigOpt(data, path, field, "Your Type", _Game.resourceManager.getYourTypeConfig, YourTypeConfig)
end
  ```

And finally, in the generator script itself, in `doc/game/generate.py`:
- Add the appropriate entry to one of the tables in the `docld_to_lua_value` function, in order for other classes to be able to reference your resource type.

## 4. Add structure entry to schema
The last step is to add a resource reference schema for this type. In `schemas/_structures`, add a file named the same as the class (but starting with a capital letter) with the following contents:

(example: `schemas/_structures/Projectile.json`)
```json
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "oneOf": [
        {
            "type": "string"
        },
        {
            "$ref": "../projectile.json"
        }
    ]
}
```

Make sure to replace `projectile.json` with the appropriate schema for your resource type.
This allows other schemas to recognize and be able to resolve references to your resource type, regardless of whether it's a string (file path), or a resource defined inline.

## 5. Test the result
You should be able to define your custom resource now! Just remember to provide the appropriate `$schema` value. Remember to count the `../`'s, as the deeper you are in your game's directory tree, the more of these you need to add in order for Visual Studio Code to be able to accept your schema definition. When this is done flawlessly, you can be nearly sure that the resource will be loaded properly! You can always check the log file to see whether the resource has been actually loaded:
```
[3.929488] [ResourceManager2] test/my_resource.json OK!
```
The other thing to keep in mind is that the Config Class generator script can sometimes generate an incorrect Lua syntax (or even crash!), which might result in the resource not being properly loaded. The generator might not do too well when it comes to very complex structures, but I'll do my best to avoid these situations! You can always report any problems on the [Issues](https://github.com/jakubg1/OpenSMCE/issues) page.

As you can see, there are a lot of things to be automated in order for resources to be properly dynamically defined. I don't want to lose the power Visual Studio Code gives me with its type inferring, so that will stay! Most likely, the Python script will grow instead and automatically define all the required functions, both for Config Class Utils and for the Resource Manager.