> [!NOTE]
Note: This document was AI-generated via claude sonnet 4.6 and is a work in progress. Things may change in the future.

# FunkinView Lua Scripting API Reference

This document covers the Lua scripting system exposed by **FunkinView** across three core classes: `PlayField`, `FunkinViewLua`, and `CustomLuaSpriteComponent`. Together they form the complete surface available to `.lua` script files loaded by the engine.

---

## Table of Contents

1. [Overview](#overview)
2. [Script Lifecycle & Hook Functions](#script-lifecycle--hook-functions)
3. [PlayField Events (Hooks Called by the Engine)](#playfield-events-hooks-called-by-the-engine)
4. [Built-in Callbacks (Haxe → Lua)](#built-in-callbacks-haxe--lua)
   - [Utility](#utility)
   - [Buffer Management](#buffer-management)
   - [Program Management](#program-management)
   - [Element (Sprite) Management](#element-sprite-management)
   - [Display Helpers](#display-helpers)
   - [Texture Queries](#texture-queries)
5. [Control Flow Return Values](#control-flow-return-values)
6. [Notes & Quirks](#notes--quirks)
7. [Color Reference](#color-reference)

---

## Overview

When a chart is loaded, `FunkinViewLua` scans the chart directory for `.lua` files and loads each one as a separate `FunkinViewLuaScript` VM. It also attempts to load a stage-specific script from `stages/<stageName>.lua`.

Each script VM receives:
- All **lifecycle hook calls** via `callFunction(name, ...args)` — if you define a global function with that name in Lua, the engine will call it at the appropriate moment.
- All **registered Haxe callbacks** — Haxe-side functions that your Lua scripts can call directly by name.

```
Chart directory/
├── myScript.lua        ← loaded automatically
├── anotherScript.lua   ← loaded automatically
└── stages/
    └── myStage.lua     ← loaded if header.stage matches
```

---

## Script Lifecycle & Hook Functions

These are **global Lua functions you define** inside your script. The engine calls them at the appropriate time. All are optional — only define the ones you need.

### Initialization

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `create()` | — | After all scripts are loaded, before `createPost` |
| `createPost()` | — | After `PlayField.create()` finishes setting up all subsystems |

### Per-Frame Update

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `update(deltaTime)` | `deltaTime: Float` | Every frame, at the start of `PlayField.update()` |
| `updatePost(deltaTime)` | `deltaTime: Float` | Every frame, after note/conductor logic runs |
| `postUpdate(deltaTime)` | `deltaTime: Float` | Alias for `updatePost` |

### Rendering

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `render()` | — | At the start of `PlayField.render()` |
| `renderPost()` | — | At the end of `PlayField.render()` |
| `postRender()` | — | Alias for `renderPost` |

### Song State

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `startSong(title, difficulty)` | `title: String`, `difficulty: String` | When the song begins (countdown reaches beat 0) |
| `startSongPost(title, difficulty)` | `title: String`, `difficulty: String` | After `startSong` internal logic completes |
| `postStartSong(title, difficulty)` | `title: String`, `difficulty: String` | Alias for `startSongPost` |
| `stopSong(title, difficulty)` | `title: String`, `difficulty: String` | When the song ends naturally |
| `stopSongPost(title, difficulty)` | `title: String`, `difficulty: String` | After `stopSong` internal logic completes |
| `postStopSong(title, difficulty)` | `title: String`, `difficulty: String` | Alias for `stopSongPost` |

### Pause / Resume

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `pause()` | — | When the player pauses |
| `pausePost()` | — | After pause logic completes |
| `postPause()` | — | Alias for `pausePost` |
| `resume()` | — | When the player resumes |
| `resumePost()` | — | After resume logic completes |
| `postResume()` | — | Alias for `resumePost` |

### Conductor / Beat Tracking

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `stepHit(step)` | `step: Float` | Every conductor step |
| `beatHit(beat)` | `beat: Float` | Every conductor beat |
| `measureHit(measure)` | `measure: Float` | Every conductor measure |

### Note Events

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `hitNote(notePos, index, duration, type, timing, notesInOne)` | see below | A note is successfully hit |
| `hitNotePost(notePos, index, duration, type, timing, notesInOne)` | see below | After hit note scoring logic |
| `postHitNote(...)` | same | Alias for `hitNotePost` |
| `missNote(notePos, index, duration, type, notesInOne)` | see below | A note is missed |
| `missNotePost(notePos, index, duration, type, notesInOne)` | see below | After miss note logic |
| `postMissNote(...)` | same | Alias for `missNotePost` |
| `completeSustain(notePos, index, duration, type)` | see below | A held note completes successfully |
| `completeSustainPost(notePos, index, duration, type)` | see below | After complete sustain logic |
| `postCompleteSustain(...)` | same | Alias for `completeSustainPost` |
| `releaseSustain(notePos, index, duration, type)` | see below | A held note is released early |
| `releaseSustainPost(notePos, index, duration, type)` | see below | After release sustain logic |
| `postReleaseSustain(...)` | same | Alias for `releaseSustainPost` |

**Note hook argument reference:**

| Argument | Type | Description |
|----------|------|-------------|
| `notePos` | `Float` | Song time position of the note in milliseconds |
| `index` | `Int` | Column/lane index of the note |
| `duration` | `Float` | Hold duration (0 for tap notes) |
| `type` | `Int` | Note type identifier |
| `timing` | `Float` | Hit offset in ms (negative = early, positive = late) — *hit hooks only* |
| `notesInOne` | `Int64` | Number of stacked notes at this position |

### Game Over

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `gameOver()` | — | When health reaches zero |
| `gameOverPost()` | — | After game over logic |
| `postGameOverPost()` | — | Alias for `gameOverPost` |

### Dispose

| Hook | Arguments | Called When |
|------|-----------|-------------|
| `dispose()` | — | When the playfield is being destroyed |
| `disposePost()` | — | After dispose logic |
| `postDispose()` | — | Alias for `disposePost` |

---

## PlayField Events (Hooks Called by the Engine)

> These are the underlying Haxe `Event` objects that drive the hooks above. Listed here for reference — you do not interact with these directly from Lua.

| Event | Signature |
|-------|-----------|
| `onStartSong` | `Header -> Void` |
| `onPauseSong` | `Header -> Void` |
| `onResumeSong` | `Header -> Void` |
| `onStopSong` | `Header -> Void` |
| `onDeath` | `Header -> Int -> Void` |
| `onNoteHit` | `MetaNote -> Float -> Int64 -> Void` |
| `onNoteMiss` | `MetaNote -> Int64 -> Void` |
| `onSustainComplete` | `MetaNote -> Void` |
| `onSustainRelease` | `MetaNote -> Void` |
| `onKeyPress` | `KeyCode -> Void` |
| `onKeyRelease` | `KeyCode -> Void` |

---

## Built-in Callbacks (Haxe → Lua)

These are functions **you call from Lua**. They are registered by the engine on each script VM.

### Utility

#### `trace(string)`

Prints a message to the system console, prefixed with `FunkinViewLua:`.

```lua
trace("Hello from Lua!")
-- Output: FunkinViewLua: Hello from Lua!
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `string` | `String` | The message to print |

---

### Buffer Management

Buffers hold collections of sprite elements for batch rendering.

---

#### `customBufferNew(bufferName, minSize [, growSize, autoShrink])`

Creates a new render buffer.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `bufferName` | `String` | — | Unique key for this buffer |
| `minSize` | `Int` | — | Initial capacity |
| `growSize` | `Int` | `0` | How much to grow when full |
| `autoShrink` | `Bool` | `false` | Whether to shrink when elements are removed |

Returns `Function_Stop` on error, `Function_Continue` on success.

---

#### `updateBuffer(bufferName)`

Flushes/syncs a buffer's GPU data. Call this after modifying elements that belong to it.

| Parameter | Type | Description |
|-----------|------|-------------|
| `bufferName` | `String` | Key of the buffer to update |

---

### Program Management

Programs bind a buffer to a texture and connect it to a display layer.

---

#### `customProgramNew(programName, customBuffer)`

Creates a new render program linked to an existing buffer.

| Parameter | Type | Description |
|-----------|------|-------------|
| `programName` | `String` | Unique key for this program |
| `customBuffer` | `String` | Key of a previously created buffer |

---

#### `addTextureToProgram(programName, texturePNG [, disableAntialiasing])`

Loads an image file and attaches it as the texture for a program.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `programName` | `String` | — | Key of the target program |
| `texturePNG` | `String` | — | Path to the PNG asset (relative to asset root) |
| `disableAntialiasing` | `Bool` | `false` | Whether to use nearest-neighbour sampling |

---

#### `wipeTextureFromProgram(programName)`

Removes the texture currently attached to a program.

| Parameter | Type | Description |
|-----------|------|-------------|
| `programName` | `String` | Key of the target program |

---

#### `addProgramToDisplay(programName, toDisplay [, isBehind, atCustomProgram])`

Adds a program to a named display layer, controlling draw order.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `programName` | `String` | — | Key of the program to add |
| `toDisplay` | `String` | — | Display name: `"roof"`, `"display"`, or `"view"` |
| `isBehind` | `Bool` | `false` | If true, inserts behind `atCustomProgram` (or at the back) |
| `atCustomProgram` | `String` | `nil` | Optional reference program to insert relative to |

---

#### `removeProgramFromDisplay(programName, fromDisplay)`

Removes a program from a display layer.

| Parameter | Type | Description |
|-----------|------|-------------|
| `programName` | `String` | Key of the program to remove |
| `fromDisplay` | `String` | Display name: `"roof"`, `"display"`, or `"view"` |

---

### Element (Sprite) Management

Elements are individual renderable quads that live inside buffers.

---

#### `customElementNew(elem, x, y, w, h [, color])`

Creates a new sprite element.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `elem` | `String` | — | Unique key for this element |
| `x` | `Int` | — | X position in pixels |
| `y` | `Int` | — | Y position in pixels |
| `w` | `Float` | — | Width of the UV/texture coordinate |
| `h` | `Float` | — | Height of the UV/texture coordinate |
| `color` | `String` | `"white"` | Named color (e.g. `"red"`, `"blue"`) or integer string |

---

#### `addElementToBuffer(elemName, bufferName)`

Adds an existing element into a buffer for rendering.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `bufferName` | `String` | Key of the target buffer |

---

#### `removeElementFromBuffer(elemName, bufferName)`

Removes an element from a buffer.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `bufferName` | `String` | Key of the buffer |

---

#### `updateElementToBuffer(elemName, bufferName)`

Marks a specific element's data as dirty so the buffer will re-upload it.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `bufferName` | `String` | Key of the buffer |

---

#### `setElementPos(elemName, x, y)`

Sets the screen position of an element.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `x` | `Float` | New X position |
| `y` | `Float` | New Y position |

---

#### `getElementPosX(elemName)` → `Float`

Returns the current X position of an element.

---

#### `getElementPosY(elemName)` → `Float`

Returns the current Y position of an element.

---

#### `setElementCoordinate(elemName, w, h)`

Sets the UV/texture coordinate size of an element.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `w` | `Float` | New width coordinate |
| `h` | `Float` | New height coordinate |

---

#### `getElementCoordinateX(elemName)` → `Float`

Returns the current UV width of an element.

---

#### `getElementCoordinateY(elemName)` → `Float`

Returns the current UV height of an element.

---

#### `setElementTint(elemName, color)`

Sets the tint color of an element.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `color` | `String` | Named color or integer string |

---

#### `getElementTint(elemName)` → `String`

Returns the current tint color of an element as a string representation of its integer value.

---

#### `setElementAngle(elemName, rotation)`

Sets the rotation of an element in degrees.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `rotation` | `Float` | Rotation in degrees |

---

#### `getElementAngle(elemName)` → `Float`

Returns the current rotation of an element in degrees.

---

#### `setElementAlpha(elemName, alpha)`

Sets the opacity of an element. Affects both the alpha channel and luminance.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `alpha` | `Float` | Opacity from `0.0` (invisible) to `1.0` (fully opaque) |

---

#### `getElementAlpha(elemName)` → `Float`

Returns the current alpha value of an element.

---

#### `screenCenterElement(elemName, fromDisplay, axis)`

Centers an element relative to a display's dimensions.

| Parameter | Type | Description |
|-----------|------|-------------|
| `elemName` | `String` | Key of the element |
| `fromDisplay` | `String` | Display name: `"roof"`, `"display"`, or `"view"` |
| `axis` | `String` | `"X"`, `"Y"`, or `"XY"` (case-insensitive) |

---

### Display Helpers

#### `setDisplayAngle(fromDisplay, rotation)`

Sets the rotation of an entire display layer.

| Parameter | Type | Description |
|-----------|------|-------------|
| `fromDisplay` | `String` | Display name: `"roof"`, `"display"`, or `"view"` |
| `rotation` | `Float` | Rotation in degrees |

---

### Texture Queries

#### `getTextureCoordinateX(programName)` → `Int`

Returns the pixel width of the texture attached to a program.

| Parameter | Type | Description |
|-----------|------|-------------|
| `programName` | `String` | Key of the program |

---

#### `getTextureCoordinateY(programName)` → `Int`

Returns the pixel height of the texture attached to a program.

| Parameter | Type | Description |
|-----------|------|-------------|
| `programName` | `String` | Key of the program |

---

## Control Flow Return Values

Lua hook functions can optionally return one of these string constants to influence execution. They are primarily meaningful in multi-script setups.

| Constant | Value String | Meaning |
|----------|-------------|---------|
| `Function_Continue` | `##FUNKINVIEWLUA_FUNCTION_CONTINUE` | Default — continue processing remaining scripts |
| `Function_Stop` | `##FUNKINVIEWLUA_FUNCTION_STOP` | Stop processing — something went wrong or intentionally halted |
| `Function_StopLua` | `##FUNKINVIEWLUA_FUNCTION_STOPLUA` | Reserved — stop processing this Lua VM entirely |

Returning `nil` or nothing from a hook is treated as `Function_Continue`.

---

## Notes & Quirks

- **Display names are lowercase.** When passing display identifiers (`"roof"`, `"display"`, `"view"`) to any callback, the engine lowercases the string before looking it up via reflection. Always pass lowercase.

- **Element keys are case-sensitive.** `"mySprite"` and `"MySprite"` are different elements.

- **Colors** accept either a named color string (e.g. `"Red"`, `"White"`, `"Blue"`) or a raw integer string (e.g. `"0xFF0000FF"`). The lookup is case-insensitive but title-cased internally (first letter upper, rest lower). An unrecognized name or `nil` falls back to `Color.WHITE` (`0xFFFFFFFF`). See the [Color Reference](#color-reference) section below for all valid names.

- **Alternative hook names.** Many post-event hooks have two valid names (e.g. `updatePost` and `postUpdate`). Both are called by the engine; you only need to define one.

- **Stage scripts** are loaded from `stages/<header.stage>.lua` relative to the chart's root directory. They share the same callback surface as regular chart scripts.

- **`updateElementToBuffer` vs `updateBuffer`.** `updateElementToBuffer` marks a single element dirty; `updateBuffer` flushes the entire buffer. Use the element-level call for performance when only one sprite has changed.

- **Script errors do not crash the game.** The engine prints the error message via `FunkinViewLua.error()` and pushes `Function_Continue` for that script, allowing other scripts and normal gameplay to continue.

---

## Color Reference

Colors are passed as strings to `customElementNew` and `setElementTint`. The engine title-cases the input before looking it up (e.g. `"red"` → `"Red"`, `"GREY1"` → `"Grey1"`), so passing any capitalisation variant is fine. If no match is found the engine then tries `Std.parseInt` on the raw string — use a full **RGBA** hex integer for that path (e.g. `"0xFF0000FF"` for opaque red).

> **Format:** All color constants are stored as 32-bit **RGBA** integers — byte order is `R G B A`, e.g. `0xRRGGBBAA`.
> An alpha of `0xFF` means fully opaque; `0x00` means fully transparent.

### Neutral

| Name | Hex Value | Preview |
|------|-----------|---------|
| `"Black"` | `0x000000FF` | ⬛ |
| `"White"` | `0xFFFFFFFF` | ⬜ |

### Greys

| Name | Hex Value | Approx. Brightness |
|------|-----------|-------------------|
| `"Grey"` / `"Grey4"` | `0x7F7F7FFF` | 50% |
| `"Grey1"` | `0x1F1F1FFF` | ~12% |
| `"Grey2"` | `0x3F3F3FFF` | ~25% |
| `"Grey3"` | `0x5F5F5FFF` | ~37% |
| `"Grey5"` | `0x9F9F9FFF` | ~62% |
| `"Grey6"` | `0xBFBFBFFF` | ~75% |
| `"Grey7"` | `0xDFDFDFFF` | ~87% |

### Reds

| Name | Hex Value |
|------|-----------|
| `"Red"` | `0xFF0000FF` |
| `"Red1"` | `0x3F0000FF` |
| `"Red2"` | `0x7F0000FF` |
| `"Red3"` | `0xBF0000FF` |

### Greens

| Name | Hex Value |
|------|-----------|
| `"Green"` | `0x00FF00FF` |
| `"Green1"` | `0x003F00FF` |
| `"Green2"` | `0x007F00FF` |
| `"Green3"` | `0x00BF00FF` |

### Blues

| Name | Hex Value |
|------|-----------|
| `"Blue"` | `0x0000FFFF` |
| `"Blue1"` | `0x00003FFF` |
| `"Blue2"` | `0x00007FFF` |
| `"Blue3"` | `0x0000BFFF` |

### Primary Mixes

| Name | Hex Value | Composition |
|------|-----------|-------------|
| `"Cyan"` | `0x00FFFFFF` | Green + Blue |
| `"Magenta"` | `0xFF00FFFF` | Red + Blue |
| `"Yellow"` | `0xFFFF00FF` | Red + Green |

### Special / Named

| Name | Hex Value |
|------|-----------|
| `"Gold"` | `0xFFD700FF` |
| `"Orange"` | `0xFFA500FF` |
| `"Brown"` | `0x8B4513FF` |
| `"Purple"` | `0x800080FF` |
| `"Pink"` | `0xFFC0CBFF` |
| `"Lime"` | `0xCCFF00FF` |

### Using Raw Hex Values

If you need a color not in the list above, pass a full RGBA integer string. The engine calls `Std.parseInt` on it, so standard Haxe/JS numeric literal formats work:

```lua
-- Opaque orange-red
customElementNew("mySprite", 0, 0, 100, 100, "0xFF4500FF")

-- Semi-transparent white (alpha = 128 = 0x80)
setElementTint("mySprite", "0xFFFFFF80")
```

> **Important:** The format is `RRGGBBAA`, not `AARRGGBB`. Alpha is the **last** byte.
> A value of `0xFF` (255) in the alpha channel = fully opaque.
> A value of `0x00` (0) = fully transparent.

### Alpha Behaviour in `setElementAlpha`

`setElementAlpha` does **not** use the color name system. It takes a plain `Float` from `0.0` to `1.0` and writes directly to both the element's alpha channel (`aF`) and its luminance (`luminanceF`). This is a special shortcut — it effectively dims the entire sprite including its RGB channels.

```lua
setElementAlpha("mySprite", 0.5)   -- 50% opacity, also dims RGB
setElementAlpha("mySprite", 1.0)   -- fully visible
setElementAlpha("mySprite", 0.0)   -- invisible
```