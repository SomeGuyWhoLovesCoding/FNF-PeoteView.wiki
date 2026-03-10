*Note: This document was AI-generated via claude sonnet 4.6 and is a work in progress. Things may change in the future.

# FunkinView Lua Scripting API

Documentation for the Lua scripting system in Funkin' View. Scripts are loaded from the chart directory and can hook into gameplay events, create custom sprites, and manipulate displays.

> **Requires:** `linc_luajit_funkinview` compile flag.

---

## Script Lifecycle

Place `.lua` files inside your chart's directory. All `.lua` files found there are loaded and executed automatically. Multiple scripts can coexist — each runs independently.

### Lifecycle Callbacks

These functions are called automatically by the engine if you define them in your script.

| Function | Arguments | When it's called |
|---|---|---|
| `create()` | — | After **all** scripts in the chart directory have finished loading |
| `byChartCreation()` | — | After the chart data has been parsed |
| `update(deltaTime)` | `deltaTime: number` | Every frame while the song is running |
| `updatePost(deltaTime)` / `postUpdate(deltaTime)` | `deltaTime: number` | After the main update pass each frame |
| `render()` | — | Every render frame |
| `renderPost()` / `postRender()` | — | After the main render pass |
| `startSong(title, difficulty)` | `title: string, difficulty: string` | When the song begins playing |
| `startSongPost(title, difficulty)` / `postStartSong(title, difficulty)` | `title: string, difficulty: string` | After song start logic completes |
| `stopSong(title, difficulty)` | `title: string, difficulty: string` | When the song ends |
| `stopSongPost(title, difficulty)` / `postStopSong(title, difficulty)` | `title: string, difficulty: string` | After song stop logic completes |
| `pause()` | — | When the player pauses |
| `pausePost()` / `postPause()` | — | After pause logic completes |
| `resume()` | — | When the player resumes |
| `resumePost()` / `postResume()` | — | After resume logic completes |
| `stepHit(step)` | `step: number` | On every conductor step |
| `beatHit(beat)` | `beat: number` | On every conductor beat |
| `measureHit(measure)` | `measure: number` | On every conductor measure |
| `hitNote(songTime, index, duration, type, timing, notesInOne)` | see [Note Callbacks](#note-callbacks) | When a note is successfully hit |
| `hitNotePost(songTime, index, duration, type, timing, notesInOne)` / `postHitNote(...)` | same as `hitNote` | After note hit logic completes |
| `missNote(songTime, index, duration, type, notesInOne)` | see [Note Callbacks](#note-callbacks) | When a note is missed |
| `missNotePost(songTime, index, duration, type, notesInOne)` / `postMissNote(...)` | same as `missNote` | After note miss logic completes |
| `completeSustain(songTime, index, duration, type)` | see [Note Callbacks](#note-callbacks) | When a hold note is fully completed |
| `completeSustainPost(songTime, index, duration, type)` / `postCompleteSustain(...)` | same as `completeSustain` | After sustain complete logic |
| `releaseSustain(songTime, index, duration, type)` | see [Note Callbacks](#note-callbacks) | When the player releases a hold early |
| `releaseSustainPost(songTime, index, duration, type)` / `postReleaseSustain(...)` | same as `releaseSustain` | After sustain release logic |
| `gameOver()` | — | When the player dies |
| `gameOverPost()` / `postGameOverPost()` | — | After game over logic completes |
| `dispose()` | — | When the playfield is being torn down |
| `disposePost()` / `postDispose()` | — | After dispose logic completes |

> **Note on `Post`/`post` variants:** Most callbacks have a `Post`/`post` alternative name. Both are called every time — pick whichever naming convention you prefer and stay consistent.

---

## Note Callbacks

All note-related callbacks receive the note's fields unpacked as individual arguments rather than a table. The exact set of arguments varies by callback type.

### Hit callbacks — `hitNote`, `hitNotePost`, `postHitNote`

| Argument | Type | Description |
|---|---|---|
| `songTime` | number | The note's position in song time (milliseconds) |
| `index` | number | The note's index within its strumline |
| `duration` | number | Hold length in milliseconds (`0` for tap notes) |
| `type` | number | The lane/type index of the note |
| `timing` | number | Hit offset in milliseconds — negative means early, positive means late |
| `notesInOne` | number | Number of notes stacked at this position (typically `1`) |

### Miss callbacks — `missNote`, `missNotePost`, `postMissNote`

| Argument | Type | Description |
|---|---|---|
| `songTime` | number | The note's position in song time (milliseconds) |
| `index` | number | The note's index within its strumline |
| `duration` | number | Hold length in milliseconds (`0` for tap notes) |
| `type` | number | The lane/type index of the note |
| `notesInOne` | number | Number of notes stacked at this position (typically `1`) |

> Miss callbacks do not receive a `timing` argument — there is no hit offset on a miss.

### Sustain callbacks — `completeSustain`, `completeSustainPost`, `postCompleteSustain`, `releaseSustain`, `releaseSustainPost`, `postReleaseSustain`

| Argument | Type | Description |
|---|---|---|
| `songTime` | number | The note's position in song time (milliseconds) |
| `index` | number | The note's index within its strumline |
| `duration` | number | Hold length in milliseconds |
| `type` | number | The lane/type index of the note |

---

## Built-in Functions

### Utility

```lua
trace(string)
```
Prints a message to the console, prefixed with `FunkinViewLua:`.

---

## Custom Sprite API

Allows you to create and manage custom visual elements from Lua. All functions below are registered as global callbacks available in your scripts.

> **Note:** The implementations for all Custom Sprite callbacks are currently placeholders. The signatures below are based on their intended design and will be updated once the implementations are filled in.

### Creating Objects

#### `customBufferNew(startCount, growCount, autoShrink)`
Creates a new sprite buffer and returns a handle to it.

| Parameter | Type | Description |
|---|---|---|
| `startCount` | number | Initial capacity of the buffer |
| `growCount` | number | How much the buffer grows when it runs out of space |
| `autoShrink` | bool | Whether the buffer automatically shrinks when elements are removed |

**Returns:** A handle to the new buffer.

---

#### `customProgramNew(customBuffer)`
Creates a new render program attached to a buffer.

| Parameter | Type | Description |
|---|---|---|
| `customBuffer` | handle | The buffer returned by `customBufferNew` |

**Returns:** A handle to the new program.

---

#### `customElemNew(x, y, w, h, color)`
Creates a new sprite element.

| Parameter | Type | Description |
|---|---|---|
| `x` | number | X position |
| `y` | number | Y position |
| `w` | number | Width |
| `h` | number | Height |
| `color` | number | Tint color (e.g. `0xFFFFFF` for white) |

**Returns:** A handle to the new element.

---

### Adding to the Scene

#### `addElementToBuffer(customElem, customBuffer)`
Adds a sprite element into a buffer so it will be rendered.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Element from `customElemNew` |
| `customBuffer` | handle | Buffer from `customBufferNew` |

---

#### `addTextureToProgram(customProgram, texturePNG)`
Binds a PNG texture to a render program.

| Parameter | Type | Description |
|---|---|---|
| `customProgram` | handle | Program from `customProgramNew` |
| `texturePNG` | string | Path to the PNG file |

---

#### `addProgramToDisplay(customProgram, toDisplay, isBehind)`
Attaches a render program to a display layer.

| Parameter | Type | Description |
|---|---|---|
| `customProgram` | handle | Program from `customProgramNew` |
| `toDisplay` | handle | The target display (`"view"`, `"display"`, or `"roof"`) |
| `isBehind` | bool | If `true`, renders behind existing display content |

---

### Updating

#### `updateElementToBuffer(customElem, customBuffer)`
Pushes updated element data into the buffer. Call this after changing element properties to apply the changes.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | The element to update |
| `customBuffer` | handle | The buffer it belongs to |

---

#### `updateDisplay(display)`
Forces a display to redraw.

| Parameter | Type | Description |
|---|---|---|
| `display` | handle | The display to update |

---

#### `updateBuffer(customBuffer)`
Flushes buffer changes to the GPU.

| Parameter | Type | Description |
|---|---|---|
| `customBuffer` | handle | The buffer to flush |

---

#### `setDisplayAngle(display, rotation)`
Sets the rotation of a display.

| Parameter | Type | Description |
|---|---|---|
| `display` | handle | The display to rotate |
| `rotation` | number | Rotation angle in degrees |

---

### Setting Element Properties

All property setters take effect the next time `updateElementToBuffer` is called for that element.

#### `setElementPos(customElem, x, y)`
Sets the position of an element.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `x` | number | New X position |
| `y` | number | New Y position |

---

#### `setElementCoordinate(customElem, w, h)`
Sets the size of an element.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `w` | number | New width |
| `h` | number | New height |

---

#### `setElementTint(customElem, color)`
Sets the tint color of an element.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `color` | number | Color value (e.g. `0xFF0000` for red) |

---

#### `setElementAlpha(customElem, alpha)`
Sets the opacity of an element.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `alpha` | number | Opacity from `0.0` (invisible) to `1.0` (fully opaque) |

---

#### `setElementAngle(customElem, rotation)`
Sets the rotation of an element.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `rotation` | number | Rotation angle in degrees |

---

#### `screenCenterElement(customElem, axis)`
Centers an element on screen along the given axis.

| Parameter | Type | Description |
|---|---|---|
| `customElem` | handle | Target element |
| `axis` | string | `"x"` for horizontal, `"y"` for vertical, `"xy"` (or any other value) for both |

---

## PlayField Events (Haxe-side)

These are `lime.app.Event` instances on the `PlayField` object, available when extending the engine from Haxe rather than Lua.

| Event | Signature | Description |
|---|---|---|
| `onStartSong` | `Header -> Void` | Fired when the song starts |
| `onPauseSong` | `Header -> Void` | Fired when the song is paused |
| `onResumeSong` | `Header -> Void` | Fired when the song resumes |
| `onStopSong` | `Header -> Void` | Fired when the song stops |
| `onDeath` | `Header -> Int -> Void` | Fired on player death; second arg is the lane that caused it |
| `onNoteHit` | `MetaNote -> Float -> Int64 -> Void` | Fired on a successful note hit |
| `onNoteMiss` | `MetaNote -> Int64 -> Void` | Fired when a note is missed |
| `onSustainComplete` | `MetaNote -> Void` | Fired when a hold note is fully held |
| `onSustainRelease` | `MetaNote -> Void` | Fired when a hold note is released early |
| `onKeyPress` | `KeyCode -> Void` | Fired on any key press |
| `onKeyRelease` | `KeyCode -> Void` | Fired on any key release |

---

## Notes

- If a Lua script fails to load (syntax error, file error, etc.), it is skipped and an error is printed to the console. All other scripts continue to run normally.
- `create()` fires once after **all** scripts in the directory have loaded, not once per script. This means you can safely assume all sibling scripts are initialized when `create()` runs.
- Returning `"##FUNKINVIEWLUA_FUNCTION_STOP"` from a callback stops further processing for that event across all scripts.
- Returning `"##FUNKINVIEWLUA_FUNCTION_STOPLUA"` stops only the current script from processing further.
- All `Post`/`post` callback variants are purely cosmetic aliases — both names are dispatched by the engine every time.