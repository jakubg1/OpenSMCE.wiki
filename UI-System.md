> *Written for version: **Beta 4.12.0***

> [!note]
>
> This article is a work in progress.

# Overview

The UI system consists of a tree of **Nodes** (named Widgets in the code and documentation), which is stored in the `.json` files in the `ui/` game directory. The behavior of the UI is driven by the **UI Script**, which serves as an interface between the game and the UI.

# Layout

Each Node has a bunch of parameters like name, position or opacity, can have a single **Widget**, which is the graphical representation of a Node, and can have any number of children Nodes.

The hierarchy of Nodes is fixed and neither new Nodes can be added to the tree nor existing Nodes can be removed at runtime.

## Root Nodes

OpenSMCE has two root Nodes which contain the entire UI for the game. They live in the UI Manager and are currently hardcoded:

- `splash` is the Node which is loaded when the game starts. It is loaded from `ui/splash.json`.
- `root` is the Node which is present for most of the time and contains most of the game UI. It is loaded from `ui/toplevel.json`.

The `splash` node is intended to be used while the game is loading. It needs to be as lightweight as possible and should avoid pulling in too many resources. It's not the end of the world if you don't do it, but the game will be loading for quite a while in the background without any feedback provided to the user. They might think the game froze or cannot load for some reason. This is bad. Don't do that.

When the `f.initSession()` UI Script function is called, the `splash` root node is removed and the `root` root node is loaded from the file. Effectively, at all times there's exactly one of the Root Nodes in action.

# Widgets

For any Node to be rendered on the screen at all, a Widget must be attached to it by specifying a `type` field in the Node data. The widget will be drawn at the Node's position.

## Widget Types

There are numerous types of Widgets. Each type requires additional fields to be specified in the node, depending on the widget type.

### `rectangle`

Displays a simple rectangle with a solid color.

**Fields**
- `size` (Vector2) - The rectangle size, in pixels.
- `color` (Color) - The color of the rectangle.

### `sprite`

Displays a sprite. It is always anchored at the top left corner.

**Fields**
- `sprite` (Sprite) - Path to the Sprite which will be displayed. Always the first frame of the first state is rendered.

### `spriteButton`

Displays a button, which can be clicked. Buttons can be assigned callbacks to be run in the UI Script.

**Fields**
- `sprite` (Sprite) - Path to the sprite which will be displayed. The sprite must have four states, in order: idle, hovered, pressed, disabled.
- `clickSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is clicked.
- `releaseSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is released.
- `hoverSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is hovered.

### `spriteButtonCheckbox`

Displays a checkbox button, which can be clicked. Upon clicking, changes its state between the two. Buttons can be assigned callbacks to be run in the UI script, and checkboxes' state can be returned (boolean).

**Fields**
- `sprite` ([Sprite, Sprite]) - A list, containing two paths to the sprites which will be displayed. The first one will be displayed when the checkbox is unchecked, and the second one when it is checked. Each sprite must have four states, in order: idle, hovered, pressed, disabled.
- `clickSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is clicked.
- `releaseSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is released.
- `hoverSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is hovered.

### `spriteButtonSlider`

Displays a slider button, which can be clicked and dragged around within specified horizontal bounds. Buttons can be assigned callbacks to be run in the UI script, and sliders' state can be returned (number in range `[0, 1]`).

**Fields**
- `sprite` (Sprite) - Path to the sprite which will be displayed. The sprite must have four states, in order: idle, hovered, pressed, disabled.
- `bounds` ([integer, integer]) - The X offsets of respectively the minimum (0) and maximum (1) slider value.
- `clickSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is clicked.
- `releaseSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is released.
- `hoverSound` (SoundEvent) - Optional. Specifies a unique sound which will play when the button is hovered.

### `spriteProgress`

Displays a sprite. The sprite is horizontally cut depending on the sprite's progress value, which ranges from 0 to 1 and can be changed via the UI Script.

**Fields**
- `sprite` (Sprite) - Path to the Sprite which will be displayed. Always the first frame of the first state is rendered.
- `value` (number) - The initial progress bar state, in range `[0, 1]`. Defaults to 0.
- `smooth` (boolean) - If `true`, the progress bar's value will be animated smoothly.

### `text`

Displays text using the specified font. The text will be attempted to be translated using the game locale, if one has been specified in the game configuration.

**Fields**
- `text` (string) - The text or locale translation key to be rendered.
- `font` (Font) - The font which will be used to render the text.
- `align` (Vector2) - The text alignment. Defaults to `(0.5, 0)`, which means that the text will be centered horizontally and anchored at the top. `(0, 0)` will align the text to the left, `(1, 0)` - to the right.

### `textInput`

A text input field where the player can enter text.

**Fields**
- `font` (Font) - The font which will be used to render the text.
- `align` (Vector2) - The text alignment. Defaults to `(0.5, 0)`, which means that the text will be centered horizontally and anchored at the top. `(0, 0)` will align the text to the left, `(1, 0)` - to the right.
- `cursorSprite` (Sprite) - The sprite which will be rendered at the end of the text. It is a sprite with two frames, between which the game will switch to emulate cursor flashing.
- `maxLength` (integer) - How many characters at maximum can be entered into this text input field.

### `particle`

Embeds a particle spawner.

**Fields**
- `path` (ParticleEffect) - The path to the particle effect which will be used by this Node.

### `level`

A special widget type which embeds a Dummy Level. This level obeys specified level data and its map, but cannot be controlled or lost in any way. Spheres at the end of the path simply disappear.

**Fields**
- `path` (Level) - The path to the level file which should be embedded in this Node.
