With growing needs for thorough explanation of the files used by games, and a few places to put them at the same time (such as JSON schemas and HTML documentation), I've created a simple language which makes making documentation much easier - **Doc Language** (or DocLang for short).

## Overview
The Doc Language uses **\*.docl** as its file format. Before we delve into this file, it's worth knowing the entire flow of the documentation ecosystem.
This ecosystem is comprised of the following components:
- **Doc Language Files** - located in `doc/game/data/*.docl` and subfolders - are the primary source of all documentation information.
- **JSON Schema Files** - located in `schemas/*.json` and subfolders - are referenced by the files which you actually modify inside a game and are used to validate data in *Visual Studio Code*.
- **HTML Documentation Files** - located in `doc/game/out/*.html`, not included in the repository - are HTML sites designed to easily browse the game documentation without the need of having an IDE.
- **Structure Classes** - located in `src/Configs/*.lua` - are Lua classes which are part of the game code. They represent the data of a matching JSON structure, however with actual assets and other classes like Expressions baked into it, instead of raw references. They also are designed to handle backward compatibility with future versions of the engine starting from Beta 5.0.0, so the game code does not get messy elsewhere.
- **Documentation Generator** - located in `doc/game/generate.py` is a Python script which converts the **Doc Language Files** into **JSON Schema Files**, **HTML Documentation Files** [upcoming] and **Structure Classes** [upcoming], using the **Documentation Generator Data**. It's the heart of the documentation system.
- **Documentation Generator Data** - located in `doc/game/data.txt` is meant to be used for additional **HTML Documentation** pages which do not convey data for **Doc Language Files**, but the future purpose of it remains unknown for now. It will probably be deleted and superseded with more tags for **Doc Language Files**.

## Doc Language Files
Let's now look at the syntax of the files. It's really simple, kind of like Python!

- All lines which contribute to the **JSON Schema Files** start with a dash (`-`), preceded by a number of indents to indicate a hierarchy tree.
- Next, we give a **name** for the value, unless we are describing the root object, or the element of an array.
  - We can place a star (`*`) right after the name to indicate that this field is optional and may not exist in the file.
- Now, we need to assign a type for that value. We put the type in round brackets, like so: `(number)`.
  - For the type we can use:
    - a basic JSON type (`number`, `integer`, `string`, `boolean`, `array` or `object`),
    - an object type/reference used by OpenSMCE (such as `Vector2`, `Sprite`, `SoundEvent` or `CollectibleGenerator`),
    - a reference to another file by applying a `$` prefix (e.g. `$level_set_entry`),
    - or a reference to itself (`#`).
  - We can also assign a few valid types for a field by separating them with the pipe (`|`) character, e.g. `Color|ColorPalette`.
- Numbers (and integers) can also have only selected ranges allowed, by specifying them in square brackets, e.g. `[>0]`, `[<=4]` or `[>=-1,<=1]`.
- At last, we provide a description to an element by separating it with a space, dash and another space (` - `).
- For example, this line:

  `- spawnDelay* (number) [>=0] - Time between the consecutive particle spawns, in seconds.`

  defines an optional field called `spawnDelay`, which can be any non-negative number and is described as "Time between the consecutive particle spawns, in seconds.". You can use Markdown in the descriptions, by the way!

## Complex structures
Not every schema is that simple, so in this section, we will introduce some more interesting structures.

### Enums
### Type-variant objects