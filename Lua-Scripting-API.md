> [!NOTE]
This document will have you see some pretty low-level stuff, it may not change in the future.
And to be fair, most of this API's documentation are written with Generative-AI, but it should still be true to soul.

# FunkinView Lua Scripting

A LuaJIT-powered scripting layer for **Funkin' View** that lets chart creators hook into gameplay events, create custom visual elements, and manipulate the playfield at runtime.

Refer to [<img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/3b7962f0-495d-4d94-92ba-c04b6f05977b" /> Progamming in Lua](https://www.lua.org/pil/cover.html) to learn the basics of the Lua scripting language.
 
---
 
## Architecture Overview
 
The system is composed of two main lua classes:
 
| Class | Responsibility |
|---|---|
| `FunkinViewLua` | Top-level manager. Loads `.lua` files, routes function calls to all active VM instances. Also manages a dedicated isolated VM for custom note movement formulas. |
| `FunkinViewLuaScript` | Wraps a single Lua VM (`llua.State`). Handles callback registration. |
 
Components are attached to each `FunkinViewLua` instance and extend the base class `LuaComponentObject`, which provides shared access to the `FunkinViewLua` instance and its associated `PlayField`:
 
### `LuaComponentObject`
 
| Member | Type | Description |
|---|---|---|
| `parent` | `FunkinViewLua` | The owning `FunkinViewLua` instance. |
| `playField` | `PlayField` | The `PlayField` associated with `parent`. Resolved from `parent.parent` in the constructor. |
| `new(parent)` | Constructor | Initialises `parent` and resolves `playField` from `parent.parent`. |
| `addCallbacksList(vm)` | Method | Override in subclasses to register callbacks and variables on a `FunkinViewLuaScript` VM. No-op in base. |
| `updateVariablesList(vm)` | Method | Override in subclasses to update runtime variables on each frame. No-op in base. |
| `dispose()` | Method | Nulls out `parent` and `playField`. Always call `super.dispose()` in subclasses. |
 
The five main components registered on each `FunkinViewLua` instance all extend `LuaComponentObject`:
 
| Class | Responsibility |
|---|---|
| `CustomLuaSpriteComponent` | Exposes sprite/text/program/buffer APIs to Lua scripts. |
| `CustomPlayFieldComponent` | Exposes `PlayField` component APIs to Lua scripts, including the custom note movement formula system. |
| `CustomAnimationComponent` | Exposes animated sprite (`Actor`) APIs to Lua scripts. |
| `CustomNoteUtilsComponent` | Exposes noteskin utility APIs: per-note-type noteskins (`setNoteskinID`), per-strumline noteskins (`setStrumlineNoteskinByID`) and note movement formula control. |
| `CustomStrumlineComponent` | Exposes strumline manipulation APIs: mid-song mania changes, position, gap, scale, per-arrow offsets, extra runtime strumlines and note type routing. |
 
Scripts are loaded from the chart's directory. Optionally, a stage-specific script can be placed at `stages/<stageName>.lua` relative to the chart root and will be loaded automatically.
 
---
 
## Important: Returning From Callbacks
 
> [!WARNING]
> Every Lua callback function **must** return `Function_Continue` at the end. Returning any other value — or accidentally falling off the end of a function without returning — can halt execution across all subsequently loaded scripts for that callback. Always include an explicit `return Function_Continue` as the last line of every callback.
 
```lua
function beatHit(beat)
    -- do your thing
    return Function_Continue  -- REQUIRED
end
```
 
The three control values are:
 
| Value | Effect |
|---|---|
| `Function_Continue` | Default. Allows execution to continue in subsequent VM instances. |
| `Function_Stop` | Stops the callback from executing in all subsequent VMs for this call. |
| `Function_StopLua` | Stops execution in the current VM only. |
 
> [!NOTE]
> `missNote` is the one exception where the return value has gameplay meaning: returning `Function_Continue` from `missNote` **cancels** the miss, preventing health loss, score penalty, and combo break. Return nothing or `Function_Stop` to allow the miss to proceed normally.
 
---
 
## Lifecycle Callbacks
 
These are Lua functions your script can define. They are called automatically by the engine at the appropriate point in the gameplay lifecycle.
 
### Core
 
| Function | Arguments | Notes |
|---|---|---|
| `create()` | — | Called once on script load, before `createPost`. |
| `createPost()` | — | Called after the playfield finishes initializing. **Recommended entry point for stage setup and note formula registration.** |
| `update(deltaTime)` | `deltaTime: Float` | Called every frame before gameplay logic updates. |
| `updatePost(deltaTime)` | `deltaTime: Float` | Called every frame after gameplay logic updates. Also callable as `postUpdate`. |
| `render()` | — | Called every render frame. |
| `renderPost()` | — | Called after the render pass. Also callable as `postRender`. |
| `dispose()` | — | Called when the playfield begins tearing down. |
| `disposePost()` | — | Called after disposal is complete. Also callable as `postDispose`. |
 
### Song Events
 
| Function | Arguments | Notes |
|---|---|---|
| `startSong(title, difficulty)` | `title: String`, `difficulty: String` | — |
| `startSongPost(title, difficulty)` | `title: String`, `difficulty: String` | Also callable as `postStartSong`. |
| `stopSong(title, difficulty)` | `title: String`, `difficulty: String` | — |
| `stopSongPost(title, difficulty)` | `title: String`, `difficulty: String` | Also callable as `postStopSong`. |
| `startCountdown(title, difficulty)` | — | Called once before countdown, before `createPost`. add a `return Function_Stop` to stop the countdown so you're able to create story cutscenes. |
| `preTriggerEvent(name, value1, value2)` | `name: String`, `value1: String`, `value2: String` | Called right before a chart event is processed by the engine. |
| `triggerEvent(name, value1, value2)` | `name: String`, `value1: String`, `value2: String` | Called after a chart event has been processed by the engine. |
 
### Stage Events
 
| Function | Arguments | Notes |
|---|---|---|
| `onChangeStage(stage)` | `stage: String` | Called when `setStage` is used to override the active stage. |
 
### Conductor
 
| Function | Arguments |
|---|---|
| `stepHit(step)` | `step: Float` |
| `beatHit(beat)` | `beat: Float` |
| `measureHit(measure)` | `measure: Float` |
 
### Note Events
 
| Function | Arguments | Notes |
|---|---|---|
| `hitNote(pos, index, duration, type, timing, notesInOne)` | | |
| `hitNotePost(pos, index, duration, type, timing, notesInOne)` | | Also callable as `postHitNote`. |
| `missNote(pos, index, duration, type, notesInOne)` | | Returning `Function_Continue` **cancels** the miss — health/score penalties are skipped. |
| `missNotePost(pos, index, duration, type, notesInOne)` | | Also callable as `postMissNote`. |
| `completeSustain(pos, index, duration, type)` | | |
| `completeSustainPost(pos, index, duration, type)` | | Also callable as `postCompleteSustain`. |
| `releaseSustain(pos, index, duration, type)` | | |
| `releaseSustainPost(pos, index, duration, type)` | | Also callable as `postReleaseSustain`. |
 
### Pause / Resume
 
| Function | Arguments |
|---|---|
| `pause()` | — |
| `pausePost()` | Also callable as `postPause`. |
| `resume()` | — |
| `resumePost()` | Also callable as `postResume`. |
 
### Game Over
 
| Function | Arguments |
|---|---|
| `gameOver()` | — |
| `gameOverPost()` | Also callable as `postGameOver`. |
 
---
 
## Custom Note Movement Formulas

Funkin' View includes a dedicated, high-performance system for dynamically calculating note positions via Lua. Unlike standard lifecycle callbacks which run in the main script VMs, the note formula executes in its own **isolated Lua VM** that is optimized for per-frame, per-note calls.

### How It Works

1. Call `setCustomNoteMoveFormula(luaString)` from a standard Lua script (typically in `createPost`).
2. The engine compiles the string once and caches the resulting chunk in the isolated VM.
3. Every frame, for each active note, the engine calls the global `noteFormula` function inside the isolated VM.
4. The returned values are applied directly to the note sprite and its associated sustain sprite.
5. Call `resetCustomNoteMoveFormula()` to clear the formula and revert to default engine movement.

### The `noteFormula` Function

Your script string **must** define a global function named `noteFormula` with the following signature:

```lua
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    -- calculations
    return x, y, scale, sustainRot, scrollMultiplier
end
```

#### Arguments

| Argument | Type | Description |
|---|---|---|
| `diff` | Float | Time difference in milliseconds until the note must be hit. Decreases as the note approaches the receptor. |
| `scrollSpeed` | Float | The chart's scroll speed value. |
| `receptorX` | Float | X position of the receptor for this note's lane. |
| `receptorY` | Float | Y position of the receptor for this note's lane. |
| `index` | Float | The lane index (0-based). |
| `type` | Float | The note type ID. |

#### Return Values

The function must return exactly **5 values**. All returns must be numbers — returning `nil` for any value cancels the entire result for that note (see [Cancelling the Formula](#cancelling-the-formula) below).

| Return | Type | Default | Description |
|---|---|---|---|
| `x` | Float | `0` | Note sprite X position. |
| `y` | Float | `0` | Note sprite Y position. |
| `scale` | Float | `1` | Note sprite scale multiplier. |
| `sustainRot` | Float | `0` | Sustain sprite rotation in degrees. |
| `scrollMultiplier` | Float | `1` | Multiplier applied to the note's time difference (`diff`) and the sustain sprite's width (`w`). |

### Cancelling the Formula

If `noteFormula` returns `nil` for **any** of the five return values, the entire result is discarded for that note on that frame, and the engine falls back to its default movement logic. This lets you conditionally opt out per-note:

```lua
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    -- Only apply custom movement to notes within 1 second of the receptor
    if diff > 1000 then
        return nil  -- too far away, let the engine handle it
    end

    local x = receptorX + (index * 55)
    local y = receptorY - (diff * scrollSpeed)
    return x, y, 1.0, 0, 1.0
end
```

### Isolated VM Environment

The note formula runs in a **separate Lua state** from your main chart scripts. This is an intentional design choice for performance and safety. Key implications:

- **No access** to FunkinView callbacks (`trace`, `setCameraScroll`, `getProperty`, etc.)
- **No access** to global variables from other scripts (`scrollSpeed`, `curBeat`, `health`, etc.) — you must rely entirely on the 6 arguments passed to `noteFormula`
- **Full access** to standard Lua libraries (`math`, `string`, `table`, `io`, etc.)
- Use `math.sin(x)`, `math.cos(x)`, etc. — bare `sin(x)` is **not available** (standard Lua places these in the `math` table, not as globals)

### Performance Notes

> [!IMPORTANT]
> The `noteFormula` function is called **every frame, for every active note on screen**. In a 9-key chart with 50 visible notes at 60 FPS, that is 3,000 calls per second.

- The script string is compiled **once** when `setCustomNoteMoveFormula` is called. Subsequent frames reuse the cached function — there is no per-frame parsing overhead.
- Arguments are pushed as raw floats and return values are read as raw floats via direct `Lua.pushnumber` / `Lua.tonumber` calls. There is no `Dynamic` boxing or `Convert.fromLua` overhead.
- **Avoid allocating tables, strings, or closures inside `noteFormula`.** Allocating objects in a hot loop creates GC pressure that can cause frame stutters. Precompute any lookup tables outside the function body.

### Minimal Example

```lua
function createPost()
    setCustomNoteMoveFormula([[
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    local x = receptorX + (index * 55)
    local y = receptorY - (diff * scrollSpeed)
    return x, y, 1.0, 0, 1.0
end
    ]])
    return Function_Continue
end
```

### Wave Effect Example

```lua
function createPost()
    setCustomNoteMoveFormula([[
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    local spacing = 55
    local x = receptorX + (index * spacing)
    local y = receptorY - (diff * scrollSpeed)

    -- Add a subtle sine wave offset based on time and lane
    local wave = math.sin(diff * 0.005 + index * 0.8) * 8
    x = x + wave

    -- Scale notes slightly as they approach the receptor
    local proximity = math.max(0, 1.0 - diff * 0.0002)
    local scale = 0.8 + (proximity * 0.2)

    return x, y, scale, 0, 1.0
end
    ]])
    return Function_Continue
end
```

### Spiral Example

```lua
function createPost()
    setCustomNoteMoveFormula([[
-- Precompute center position (adjust these to your stage layout)
local centerX = 640
local centerY = 360

function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    -- Normalize diff into a 0-1 range based on a 2-second window
    local t = math.max(0, math.min(1, diff / 2000))

    -- Angle spreads lanes out, and rotates over time
    local angle = (index * 0.7) + (t * math.pi * 4)

    -- Radius shrinks as the note approaches hit time
    local radius = 50 + (t * 250)

    local x = centerX + math.cos(angle) * radius
    local y = centerY + math.sin(angle) * radius

    -- Scale down as notes spiral inward
    local scale = 0.5 + (t * 0.5)

    return x, y, scale, angle * (180 / math.pi), 1.0
end
    ]])
    return Function_Continue
end
```

### Conditional with Scroll Multiplier

This example demonstrates conditionally applying a custom formula only to specific note types, utilizing the `scrollMultiplier` return value to alter the note's effective speed and sustain width, and disabling the formula on a specific beat.

```lua
function createPost()
    setCustomNoteMoveFormula([[
        function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
            if type == 1 then
                -- Apply custom sine wave movement and increase scroll multiplier to 1.3
                return receptorX+(math.sin(diff*(0.02+(0.005*((index%5)-2))))*20), receptorY-(diff*1.3), 1.0, 5.0, 1.3
            else
                return nil -- Fall back to default engine movement for other note types
            end
        end
    ]])
    return Function_Continue
end

function beatHit(beat)
    if beat == 8 then
        resetCustomNoteMoveFormula() -- Disable custom movement on beat 8
    end
    return Function_Continue
end
```

---

## 

## Built-in Chart Events

The engine includes a native event system that automatically processes specific chart events based on their timestamp. When an event is triggered, the engine calls the `preTriggerEvent` Lua callback, executes the native event logic, and then calls the `triggerEvent` Lua callback.

### Supported Native Events

| Event Name | `value1` | `value2` | Description |
|---|---|---|---|
| `Camera Zoom` / `Add Camera Zoom` | `Float` (default: `0.015`) | `Float` (default: `0.003`) | Adds the values to the `view` and `display` field of view (FOV) respectively. |
| `Change Scroll Speed` | `Float` (default: `1`) | *Ignored* | Sets the playfield's scroll speed to the specified value. |
| `Screen Shake` | `String` (CSV) | `String` (CSV) | Applies a screen shake effect. See [Screen Shake Format](#screen-shake-format) below. |

#### Screen Shake Format

The `Screen Shake` event uses comma-separated values for `value1` and `value2` to control the shake intensity, duration, and axes.

**`value2` Format:** `time, view_intensity, view_x_axis, view_y_axis`
- `time`: Duration of the shake in **seconds**.
- `view_intensity`: Shake intensity for the `view` camera.
- `view_x_axis`, `view_y_axis`: Axis toggles. If provided as empty strings, the respective axis is disabled.

**`value1` Format:** `unused, display_intensity, display_x_axis, display_y_axis`
- `display_intensity`: Shake intensity for the `display` camera.
- `display_x_axis`, `display_y_axis`: Axis toggles.

> [!NOTE]
> The shake effect is processed over time via an internal timer. The intensity values are divided by 16 and multiplied by the respective display's width (for X) or height (for Y) to calculate the final shake offset.

---
 
## Lua API Reference
 
All functions below are available from any loaded Lua script.
 
### Utility
 
```lua
trace(message)
-- Prints a message to the console.
```
 
### Global Variables
 
These variables are set once at script load time and reflect the state of the engine at that moment.
 
#### Control Flow
 
| Variable | Type | Description |
|---|---|---|
| `Function_Stop` | `String` | Return this to stop the callback from executing in all subsequent VM instances. |
| `Function_Continue` | `String` | Return this to continue execution in the next VM. Required at the end of every callback. |
| `Function_StopLua` | `String` | Return this to stop execution in the current VM only. |
 
#### Engine / Build
 
| Variable | Type | Description |
|---|---|---|
| `buildTarget` | `String` | The current platform name (e.g. `"Windows"`, `"Linux"`, `"Mac"`). |
| `version` | `String` | The current engine version string (`MainMenu.fnfpVer`). |
| `modFolder` | `String` | Path to the active mod/custom asset folder. Alias of `currentModDirectory`. |
| `currentModDirectory` | `String` | Path to the current mod/custom asset directory. |
 
#### Song / Chart
 
| Variable | Type | Description |
|---|---|---|
| `songName` | `String` | The display song name (respects any custom name override). |
| `loadedSongName` | `String` | The raw song name from the chart header. |
| `chartPath` | `String` | The directory path of the loaded chart. |
| `songLength` | `Float` | Total length of the song in milliseconds (`Mixer.length`). |
| `songPosition` | `Float` | The song position in milliseconds at the time the script was loaded. |
| `startedCountdown` | `Bool` | Whether the countdown has started. Initially `false`. |
| `loadedStage` | `String` | The stage name from the chart header. |
| `curStage` | `String` | The current active stage name (respects any custom stage override). |
| `scrollSpeed` | `Float` | The chart's scroll speed. |
| `playbackRate` | `Float` | The current playback speed multiplier (`Mixer.speed`). |
 
#### Conductor
 
| Variable | Type | Description |
|---|---|---|
| `curBpm` | `Float` | The BPM value from the chart header. |
| `bpm` | `Float` | The conductor's current live BPM (`Main.conductor.bpm`). |
| `crochet` | `Float` | Duration of one beat in milliseconds (`Main.conductor.crochet`). |
| `stepCrochet` | `Float` | Duration of one step in milliseconds (`Main.conductor.stepCrochet`). |
| `measureCrochet` | `Float` | Duration of one measure in milliseconds (`Main.conductor.measureCrochet`). |
| `curStep` | `Float` | The conductor's current step counter (`Main.conductor.curStep`). |
| `curBeat` | `Float` | The conductor's current beat counter (`Main.conductor.curBeat`). |
| `curMeasure` | `Float` | The conductor's current measure counter (`Main.conductor.curMeasure`). |
 
#### Score / Gameplay State
 
| Variable | Type | Description |
|---|---|---|
| `score` | `number` | The player's current score. **Converted from Haxe Int64 to Lua number.** |
| `misses` | `number` | The player's current miss count. **Converted from Haxe Int64 to Lua number.** |
| `combo` | `number` | The player's current combo. **Converted from Haxe Int64 to Lua number.** |
| `deaths` | `Int` | The number of times the player has died (`playField.deathCounter`). |
| `totalNotesHit` | `number` | Accuracy numerator — total weighted notes hit (`playField.accuracy.left`). |
| `totalPlayed` | `number` | Accuracy denominator — total weighted notes played (`playField.accuracy.right`). |
| `inGameOver` | `Bool` | Whether the field is currently in the game over sequence (`playField.field?.isInGameOver`). |
| `botPlay` | `Bool` | Whether bot play is enabled (`playField.botplay`). |
| `practice` | `Bool` | Whether practice mode is enabled (`playField.practiceMode`). |
| `health` | `Float` | The player's current health (`playField.health`). |

> [!IMPORTANT]
> **Int64 Number Handling**
> 
> The engine uses Haxe `Int64` internally for score, misses, and combo to support large numbers without overflow. However, Lua uses double-precision floating point numbers with a maximum safe integer of 2^53 (≈9 quadrillion).
> 
> **Automatic Conversion:**
> - **Haxe → Lua:** Int64 values are automatically converted to Lua numbers using `Tools.int64ToFloat()`
> - **Lua → Haxe:** Lua numbers are converted back to Int64 using `Int64.fromFloat()`
> 
> **Precision Warning:** Values beyond 2^53 will lose precision when passed to Lua. For normal gameplay, this limit is practically unreachable (it would take billions of years of max score per frame to exceed).
> 
> **Lua Script Usage:**
> ```lua
> function update()
>     -- Works normally - Lua treats them as numbers
>     setTextString(getScoreText(), "Score: " .. score)
>     setTextString(getWatermarkText(), "Misses: " .. misses)
> end
> 
> function hitNote()
>     -- Adding values works seamlessly
>     addScore(100)  -- Lua number 100 → Int 100
>     addMisses(1)   -- Lua number 1 → Int 1
> end
> ```
> 
> **Troubleshooting:** If you see errors like `attempt to concatenate global 'score' (a nil value)` or `attempt to concatenate global 'misses' (a table value)`, ensure `updateVariablesList` is being called each frame to refresh these values in the Lua context.
 
#### Screen / Settings
 
| Variable | Type | Description |
|---|---|---|
| `screenWidth` | `Int` | The current render width of the game window (`Main.VARIABLE_WIDTH`). |
| `screenHeight` | `Int` | The current render height of the game window (`Main.VARIABLE_HEIGHT`). |
| `downscroll` | `Bool` | Whether downscroll is enabled in preferences. |
| `frameRate` | `Int` | The configured frame rate from graphics settings. |
| `hideHud` | `Bool` | Whether the HUD is hidden in preferences. |
| `smoothHealthbar` | `Bool` | Whether smooth healthbar is enabled. |
| `scoreZoom` | `Bool` | Whether score text bopping is enabled. |
| `cameraZoomOnBeat` | `Bool` | Whether camera zooming on beat is enabled. |
 
---
 
### Buffers
 
Buffers hold collections of sprite elements for batch rendering. You must call `updateBuffer` after modifying any element inside it.
 
```lua
customBufferNew(bufferName, minSize, growSize, autoShrink)
-- Creates a new named buffer.
-- bufferName: String  (must not be empty or nil)
-- minSize:    Int
-- growSize:   Int     (default: 0)
-- autoShrink: Bool    (default: false)
 
updateBuffer(bufferName)
-- Flushes and re-uploads the buffer's data to the GPU.
-- Call this after any element modification to see the change rendered.
```
 
---
 
### Programs
 
A program links a buffer to a texture for rendering. Programs are what get added to displays.
 
```lua
customProgramNew(programName, customBuffer)
-- Creates a new render program attached to an existing buffer.
 
addTextureToProgram(programName, texturePNG, disableAntialiasing)
-- Loads a PNG from the assets folder and binds it to the program.
-- texturePNG:          String  (relative asset path, e.g. "images/myTexture.png")
-- disableAntialiasing: Bool    (default: false)
 
wipeTextureFromProgram(programName)
-- Unbinds and removes the texture from the program.
 
addProgramToDisplay(programName, toDisplay, isBehind, atCustomProgram)
-- Adds the program to a named display ("display", "view", or "roof").
-- isBehind:        Bool   (default: false) — render behind existing programs
-- atCustomProgram: String (optional) — insert relative to another named program
 
removeProgramFromDisplay(programName, fromDisplay)
-- Removes the program from the specified display.
-- NOTE: When the scripting system is disposed, all programs are automatically
-- removed from their parent displays. You only need to call this manually
-- if you want to remove a program mid-game.
 
getTextureCoordinateX(programName) --> Int  -- texture pixel width
getTextureCoordinateY(programName) --> Int  -- texture pixel height
```
 
---
 
### Elements (Sprites)
 
Sprite elements live inside buffers. After changing any property, call `updateElementToBuffer` then `updateBuffer` to push the changes to the GPU.
 
```lua
customElementNew(elem, x, y, w, h, color)
-- Creates a new sprite element.
-- x, y:  Int    (position)
-- w, h:  Float  (size / UV coordinates)
-- color: String (color name or "0xAARRGGBB" hex, default: "white")
 
-- Buffer management
addElementToBuffer(elemName, bufferName)
removeElementFromBuffer(elemName, bufferName)
updateElementToBuffer(elemName, bufferName)
-- Marks the element dirty so the buffer re-uploads it on the next updateBuffer call.
 
-- Position
setElementPos(elemName, x, y)
getElementPosX(elemName) --> Float
getElementPosY(elemName) --> Float
 
-- Size / UV coordinates
setElementCoordinate(elemName, w, h)
getElementCoordinateX(elemName) --> Float
getElementCoordinateY(elemName) --> Float
 
-- Color / tint
setElementTint(elemName, color)
getElementTint(elemName) --> String  -- returns "0xAARRGGBB"
 
-- Alpha (0.0 – 1.0)
setElementAlpha(elemName, alpha)
getElementAlpha(elemName) --> Float
 
-- Rotation (degrees)
setElementAngle(elemName, rotation)
getElementAngle(elemName) --> Float
 
-- Centering
screenCenterElement(elemName, fromDisplay, axis)
-- axis: "X", "Y", or "XY"
```
 
---

### Actors (Animated Sprites)
 
Actors are animated sprites managed by the `CustomAnimationComponent`. The API uses **String Keys** to reference actors. When you create or retrieve an actor, you get a string identifier which you then pass to all subsequent manipulation functions.

#### Retrieving Vanilla Actors

For vanilla characters that are always present in the playfield, you can retrieve their string keys directly:

```lua
getPlayer() --> String
-- Returns the string key for the player (Boyfriend).

getBF() --> String
-- Alias for getPlayer().

getSpectator() --> String
-- Returns the string key for the spectator (Girlfriend).

getGF() --> String
-- Alias for getSpectator().

getOpponent() --> String
-- Returns the string key for the opponent (Dad).
```

#### Creating Custom Actors

```lua
customActorNew(actorName, toDisplay, actorType, actorChar, x, y, fps)
-- Creates a new custom actor and registers it under the specified `actorName`.
-- actorName:  String (must not be empty or nil)
-- toDisplay:  String (e.g., "view", "display")
-- actorType:  String (the character type/spritesheet to load)
-- actorChar:  String (specific character configuration)
-- x, y:       Int
-- fps:        Int

addCustomActor(actorName)
-- Adds the registered custom actor to its display/buffer so it can be rendered.
-- actorName: String (the key used in customActorNew)
```

#### Animation Control

```lua
playCustomActorAnimation(actorName, anim, loop)
-- Plays a specific animation.
-- actorName: String
-- anim:      String
-- loop:      Bool (default: false)
 
stopCustomActorAnimation(actorName)
-- Stops the currently playing animation.
 
setCustomActorFinishAnim(actorName, anim)
-- Sets the animation to automatically play once the current animation finishes.
-- actorName: String
-- anim:      String
```

#### Mania / Pose Helpers

```lua
playSingIdCustomActorAnimation(actorName, index, loop)
-- Plays an animation mapped to a specific sing index (useful for >4 mania).
-- actorName: String
-- index:     Int
-- loop:      Bool
 
playMissIdCustomActorAnimation(actorName, index, loop)
-- Plays an animation mapped to a specific miss index.
 
preComputeCustomActorSingPoses(actorName, anims)
-- Precomputes sing poses for a list of animations to optimize runtime performance.
-- actorName: String
-- anims:     Array<String>
 
preComputeCustomActorMissPoses(actorName, anims)
-- Precomputes miss poses for a list of animations.
```

#### Properties

```lua
setCustomActorPos(actorName, x, y)
getCustomActorPosX(actorName) --> Float
getCustomActorPosY(actorName) --> Float
 
setCustomActorAngle(actorName, r)
getCustomActorAngle(actorName) --> Float
 
setCustomActorFPS(actorName, fps)
getCustomActorFPS(actorName) --> Float
 
getCustomActorTag(actorName) --> String
 
setCustomActorShake(actorName, shake)
-- Enables or disables the shaking effect.
-- actorName: String
-- shake:     Bool
 
setCustomActorStartToEndShakeFrames(actorName, start, end)
-- Sets the frame range for the shake effect.
-- actorName: String
-- start, end: Int
 
getCustomActorFrameRange(actorName) --> Int
-- Returns the total number of frames in the current animation range.
```

---
 
### Text Elements
 
Text elements automatically bind to a live gameplay value (such as `score` or `combo`) and update it on screen each frame.
 
```lua
customTextNew(textElem, x, y, toDisplay, text, font, color, outlineSize, outlineColor)
-- Creates a new text element.
-- textElem:     String  — unique identifier for this text element
-- x, y:         Int     — position
-- toDisplay:    String  — a PlayField field name to track (e.g. "score", "combo", "accuracy")
-- text:         String  — the format string displayed (use markers for styled sections, see below)
-- font:         String  (default: "vcr")
-- color:        String  (default: "white")
-- outlineSize:  Int     (default: 0)
-- outlineColor: String  (default: "black")
 
-- Visibility (use these to show/hide without recreating)
customTextHide(textElem)
-- Hides the text element by removing its program from the display.
-- textElem: String
 
customTextShow(textElem)
-- Shows the text element by re-adding its program to the display.
-- textElem: String
 
hideText(textElem)  -- Alias for customTextHide
showText(textElem)  -- Alias for customTextShow
 
-- Position
setTextPos(textElem, x, y)
getTextPosX(textElem) --> Float
getTextPosY(textElem) --> Float
 
-- Content
setTextString(textElem, text)
getTextString(textElem) --> String
 
-- Color
setTextColor(textElem, color)
getTextColor(textElem) --> String  -- returns "0xAARRGGBB"
 
setTextOutlineColor(textElem, color)
getTextOutlineColor(textElem) --> String
 
setTextOutlineSize(textElem, size)
getTextOutlineSize(textElem) --> Float
 
-- Alpha (0.0 – 1.0)
setTextAlpha(textElem, alpha)
getTextAlpha(textElem) --> Float
 
-- Centering
screenCenterText(textElem, axis)
-- axis: "X", "Y", or "XY"
 
-- Text Layout & Formatting
setTextMultiline(textElem, value)
-- Enables or disables multiline text rendering.
-- textElem: String
-- value:    Bool
 
getTextMultiline(textElem) --> Bool
-- Returns whether multiline is enabled.
 
setTextAlignment(textElem, value)
-- Sets the text alignment.
-- textElem: String
-- value:    String — "LEFT", "CENTER", or "RIGHT" (case-insensitive)
 
getTextAlignment(textElem) --> String
-- Returns the current alignment as "LEFT", "CENTER", or "RIGHT".
 
setTextSpacerPercent(textElem, value)
-- Sets the spacing between lines as a percentage of text size.
-- textElem: String
-- value:    Float (e.g., 1.0 = 100% of text height)
 
getTextSpacerPercent(textElem) --> Float
-- Returns the current line spacing percentage.
```
 
#### Built-in HUD Text Access
 
The engine provides direct access to the built-in HUD text elements for easy modification.

```lua
getScoreText() --> String
-- Returns the string key for the built-in score text element.
-- Use this key with other text manipulation functions to modify the score display.

getWatermarkText() --> String
-- Returns the string key for the built-in watermark text element.
-- Use this key with other text manipulation functions to modify the watermark display.
```
 
#### Inline Text Formatting — `setTextFormatMarkerPairs`
 
Text elements support inline color formatting via marker pairs. A marker is a delimiter string embedded in your text string that switches the color (and optional outline) for everything between a pair of identical markers.
 
```lua
setTextFormatMarkerPairs(textElem, pairs)
-- Applies a list of marker-color rules to the text element.
-- textElem: String       — name of an existing text element
-- pairs:    Array<Table> — list of marker definitions (see format below)
```
 
Each entry in `pairs` is a table with the following fields:
 
| Field | Type | Required | Description |
|---|---|---|---|
| `marker` | String | Yes | The delimiter string used in the text (e.g. `"#"`, `"^"`, `"_bold_"`) |
| `color` | String | Yes | Color applied to text between this marker pair |
| `outlineColor` | String | No | Outline color for this section (default: `"0x00000000"`) |
| `outlineSize` | Float | No | Outline thickness for this section (default: `0.0`) |
 
**Example:**
 
```lua
customTextNew("myText", 0, 0, "display", "#Hello# ^World^", "vcr", "white")
 
setTextFormatMarkerPairs("myText", {
    { marker = "#", color = "0xffff0000" },
    { marker = "^", color = "0xff00ddff", outlineColor = "black", outlineSize = 2.0 }
})
 
screenCenterText("myText", "XY")
```
 
---
 
### PlayField Functions
 
These functions are provided by `CustomPlayFieldComponent` and expose gameplay-level controls to Lua scripts.
 
```lua
-- Property Access
getProperty(name) --> Dynamic
-- Returns the value of a named property on the PlayField instance via reflection.
-- name: String
 
setProperty(name, value)
-- Sets a named property on the PlayField instance via reflection.
-- name:  String
-- value: Dynamic
 
-- Song Control
loadSong(songDir)
-- Exits the current state and loads a new song by directory path.
-- songDir: String
 
endSong()
-- Ends the current song and returns to the main menu. Also known as `exitSong()`
 
restartSong(skipTransition)
-- Restarts the current song.
-- skipTransition: Bool (default: false)
 
setSongPosition(time)
-- Seeks the song to the given time in milliseconds.
-- Clamps to [0, songLength - 1000]. Has no effect if the song hasn't started,
-- has ended, is paused, or the playfield is disposed.
-- time: Float
 
setStage(stage)
-- Overrides the current stage name and fires the onChangeStage callback.
-- stage: String (must not be empty or nil)
 
setPlaybackRate(speed)
-- Sets the playback speed multiplier (Mixer.speed).
-- speed: Float
 
-- Custom Note Movement
setCustomNoteMoveFormula(script)
-- Sets a custom Lua script string to calculate note positions each frame.
-- The string must define a global `noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)`
-- function that returns 5 values: x, y, scale, sustainRot, scrollMultiplier.
-- The script is compiled once and executed in an isolated VM.
-- script: String (must not be nil; use resetCustomNoteMoveFormula to clear)

resetCustomNoteMoveFormula()
-- Clears the custom note movement formula and closes its isolated VM,
-- reverting to default engine note movement.

-- Accuracy
getAccuracyString() --> String
-- Returns a formatted accuracy string from the Accuracy object.
 
-- Health Multipliers
healthGainMult(lane) --> Float
-- Returns the health gain multiplier for the given lane index.
-- lane: Int
 
healthLossMult(lane) --> Float
-- Returns the health loss multiplier for the given lane index.
-- lane: Int
 
setHealthGainMult(lane, value)
-- Sets the health gain multiplier for the given lane index.
-- lane: Int
-- value: Float
 
setHealthLossMult(lane, value)
-- Sets the health loss multiplier for the given lane index.
-- lane: Int
-- value: Float
 
setHealth(health)
-- Directly sets the player's health.
-- health: Float
 
-- Score Manipulation
addScore(value)
-- Adds an integer value to the current score.
-- value: number (automatically converted to Int)
 
addMisses(value)
-- Adds an integer value to the current miss counter.
-- value: number (automatically converted to Int)
 
addCombo(value)
-- Adds an integer value to the current combo.
-- value: number (automatically converted to Int)
 
resetCombo()
-- Resets the combo counter to 0.
 
addDeath()
-- Increments the death counter by 1.
 
-- Camera Control
turnOnCustomCamera()
-- Enables custom camera control, allowing you to manipulate the camera freely.
 
turnOffCustomCamera()
-- Disables custom camera control, returning to engine-controlled camera.
 
setDefaultCameraPosition(lane, x, y)
-- Sets the default camera position for a specific lane.
-- lane: Int
-- x, y: Float
 
addZoom(fromDisplay, value)
-- Adds zoom from a specific camera.
-- fromDisplay: String ("view" or "display")
-- value: Float
 
setCameraScroll(x, y)
-- Sets the target camera position on the field's targetCamera point.
-- x, y: Float
 
addCameraScroll(x, y)
-- Adds an offset to the target camera position.
-- x: Float (default: 0)
-- y: Float (default: 0)
 
getCameraScrollX() --> Float
-- Returns the current target camera X position.
 
getCameraScrollY() --> Float
-- Returns the current target camera Y position.
 
setCameraFollowPoint(x, y)
-- Sets the view display's scroll position directly.
-- x, y: Float
 
addCameraFollowPoint(x, y)
-- Adds an offset to the view display's scroll position.
-- x: Float (default: 0)
-- y: Float (default: 0)
 
getCameraFollowX() --> Float
-- Returns the current view scroll X.
 
getCameraFollowY() --> Float
-- Returns the current view scroll Y.
 
setCameraShake(camera, x, y)
-- Sets the shake offset on the playfield's shake point.
-- camera: String ("view" or "display")
-- x, y:   Float
 
-- Health Bar Customization
turnOnCustomHealthBarColor()
-- Enables custom health bar coloring.
 
turnOffCustomHealthBarColor()
-- Disables custom health bar coloring, returning to default.
 
setHealthBarColorsLeft(colors)
-- Sets the left side (player) health bar gradient colors.
-- colors: Array<String> — array of hex color strings (e.g., `{"0xFF0000", "0x00FF00"}`)
 
setHealthBarColorsRight(colors)
-- Sets the right side (opponent) health bar gradient colors.
-- colors: Array<String> — array of hex color strings
 
-- Event Trigger (WIP)
triggerEvent(name, values)
-- Triggers a named chart event. (Currently a no-op stub.)
-- name:   String
-- values: Array<String>
```
 
---
 
### Strumline Functions

These functions are provided by `CustomStrumlineComponent` and expose the note system's strumlines to Lua scripts.

Strumline ids: `0` = opponent, `1` = player, `2`+ = extra strumlines appended with `addStrumline`. Arrow indexes are `0`-based within a strumline.

> [!IMPORTANT]
> Strumline functions need the note system to exist. Call them from `createPost` or later — calling them from `create` logs an error and returns `Function_Stop` (getters return `0`).

```lua
-- ── Mania ──────────────────────────────────────────────────────
changeStrumlineMania(id, mania)
-- Resizes a strumline to `mania` arrows. You can only go BELOW the chart's
-- absolute mania (the value from the song metadata, see getAbsoluteMania) —
-- anything above it is rejected with an error. Keybinds update automatically.
-- Shrinking removes the extra receptor arrows from the GPU buffer so no
-- ghosts are left rendering; growing re-adds fresh arrows fully skinned,
-- positioned and clip-resolved.
-- id: Int, mania: Int (1 ... getAbsoluteMania())

getStrumlineMania(id) --> Int
-- Current arrow (receptor) count of the strumline.

getAbsoluteMania() --> Int
-- The chart's absolute mania. changeStrumlineMania can never exceed it.

getStrumlineCount() --> Int
-- How many strumlines exist. 2 by default, more after addStrumline.

-- ── Position ───────────────────────────────────────────────────
setStrumlinePos(id, x, y)
-- Moves the strumline's base position; every arrow re-layouts automatically.
-- id: Int, x, y: Float (sub-pixel precise — see the precision note below)

getStrumlinePosX(id) --> Float
getStrumlinePosY(id) --> Float
-- The strumline's base position. Arrow `index` sits at
-- x + gap*index + offsetX, y + offsetY (plus any arrow offset, see below).

-- ── Gap / Scale ────────────────────────────────────────────────
getStrumlineGap(id) --> Float
setStrumlineGap(id, value)
-- Horizontal distance between neighbouring arrows. Float on purpose:
-- an even, fractional spread (e.g. 112.5 between 4 arrows) is exactly
-- what this is for.
-- id: Int, value: Float

getStrumlineScale(id) --> Float
setStrumlineScale(id, value)
-- Scale of every arrow on the strumline (sustain pivots follow).
-- id: Int, value: Float

-- ── Per-arrow offsets ──────────────────────────────────────────
-- Offsets are deltas RELATIVE to an arrow's layout position
-- (x + gap*index + offsetX, y + offsetY) — they read 0 when untouched.

getStrumlineArrowOffsetX(id, index) --> Float
getStrumlineArrowOffsetY(id, index) --> Float
setStrumlineArrowOffset(id, index, x, y)
setStrumlineArrowOffsetX(id, index, x)
setStrumlineArrowOffsetY(id, index, y)
-- Moves an individual arrow by an offset from its layout position.
-- id, index: Int, x, y: Float (sub-pixel, animation-friendly)

resetStrumlineArrowOffsets(id)
-- Puts every arrow of the strumline back on its layout position.

getStrumlineArrowOffsetRot(id, index) --> Float
setStrumlineArrowOffsetRot(id, index, value)
-- Local rotation (degrees) of an individual arrow, on top of whatever the
-- noteskin baked into the arrow image.
-- id, index: Int, value: Float

-- ── Extra strumlines + note type routing ───────────────────────
addStrumline(id, x, y, noteskin)
-- Appends a NEW strumline — the third-strumline-with-character starter kit.
-- It behaves like the opponent's lane: notes auto-hit, it takes no keybinds,
-- and its scripted position survives engine resets (seeks/downscroll/pauses).
-- id: Int — append-only, must equal getStrumlineCount() (2 for the first extra)
-- x, y: Float
-- noteskin: String (optional) — a registered noteskin name; also applied to
--           note sprites of type `id`, like setNoteskinID +
--           setStrumlineNoteskinByID rolled into one

assignNoteTypeToStrumline(type, id)
-- Routes every note of `type` to strumline `id`. Pass -1 as id to reset the
-- type to engine default routing (type % strumline count).
-- type: Int (0-255), id: Int (-1 to reset)
--
-- Identity mappings (type 2 -> strumline 2) work out of the box: the engine's
-- default routing is type % strumlineCount, so once addStrumline(2) bumps the
-- count to 3, type-2 notes land on strumline 2 all by themselves. Arbitrary
-- mappings (e.g. type 5 -> strumline 2) need the tiny routing swaps documented
-- in INTEGRATION.md, all funnelling into CustomStrumlineComponent.laneForType().
```

> [!IMPORTANT]
> **Auto-hit lanes and health** — non-playable strumlines (the opponent's, and anything added with `addStrumline`) drain player health when their notes auto-hit, exactly like the engine's own opponent notes do. Opt a lane out with `setHealthLossMult(lane, 0)`.

> [!NOTE]
> **Arrow offsets are transient.** Anything that re-layouts a strumline — moving or rescaling it, gap changes, noteskin swaps, engine resets — snaps arrows back to their layout positions. Scripts that animate arrows simply re-apply their offsets every frame, which is exactly what the setters are cheap enough for.

> [!NOTE]
> **Reduced-mania sections.** While a strumline is shrunk below the chart's mania, notes in the retired lanes must not be in play — charts authored for mania switches keep those lanes empty during the reduced sections. Stray notes need the spawner guard from INTEGRATION.md (Patch 1); with it they're skipped safely.

> [!NOTE]
> **Sub-pixel precision.** Every position/gap/offset number is a **Float**. On a stock engine the fractional part truncates to whole pixels; with INTEGRATION.md **Patch 7** (`Strumline.x/y/gap` and `Note.x/y` widened to Float) the sub-pixel values land on the GPU for real — precise strumline placement, truly even gaps, and smooth per-arrow animation. Mid-scroll note sprites still quantize to whole pixels (that's the packed virtual note buffer keeping its tiny footprint), while receptors, held sustains and all Lua-driven positions are sub-pixel exact.

> [!NOTE]
> **Pause survival.** `PlayField.pause()` resets every strumline to the vanilla slot formula, which flings Lua-added lanes off-screen — and while paused nothing re-asserts them, which is why the third strumline used to vanish for the whole pause. The component now installs a `pausePost` guard into every script that doesn't define its own; if your script *does* define `pausePost`, re-assert your placement inside it (see `third_strumline_demo.lua`), or apply INTEGRATION.md **Patch 6** to fix it engine-side for all scripts.

> [!NOTE]
> **Globals in `createPost`.** Standard globals (`screenWidth`, `songPosition`, `curBeat`, ...) are normally only synced on the first `update()` tick — after `createPost`. The component primes `screenWidth` / `screenHeight` itself, so centering math in `createPost` is safe; INTEGRATION.md **Patch 8** primes the full variable list engine-side.

---

### Display Utilities
 
```lua
setDisplayAngle(fromDisplay, rotation)
-- Rotates a named display (e.g. "display", "view", "roof").
```
 
---
 
### Named Color Reference
 
Named colors are matched case-insensitively, so `"white"`, `"White"`, and `"WHITE"` all resolve to the same value.
 
> [!NOTE]
> Hex values are shown in both the engine's Lua-facing format (`0xAARRGGBB`) and as HTML `rgba()` for reference. The internal `Color.hx` constants use `0xRRGGBBAA` byte order, which is the reverse.
 
| Name | `0xAARRGGBB` | `rgba()` | Preview |
|---|---|---|---|
| `Black` | `0xFF000000` | `rgba(0, 0, 0, 1.0)` | ![](https://placehold.co/40x20/000000/000000) |
| `White` | `0xFFFFFFFF` | `rgba(255, 255, 255, 1.0)` | ![](https://placehold.co/40x20/FFFFFF/FFFFFF) |
| `Grey` | `0xFF7F7F7F` | `rgba(127, 127, 127, 1.0)` | ![](https://placehold.co/40x20/7F7F7F/7F7F7F) |
| `Grey1` | `0xFF1F1F1F` | `rgba(31, 31, 31, 1.0)` | ![](https://placehold.co/40x20/1F1F1F/1F1F1F) |
| `Grey2` | `0xFF3F3F3F` | `rgba(63, 63, 63, 1.0)` | ![](https://placehold.co/40x20/3F3F3F/3F3F3F) |
| `Grey3` | `0xFF5F5F5F` | `rgba(95, 95, 95, 1.0)` | ![](https://placehold.co/40x20/5F5F5F/5F5F5F) |
| `Grey4` | `0xFF7F7F7F` | `rgba(127, 127, 127, 1.0)` | ![](https://placehold.co/40x20/7F7F7F/7F7F7F) |
| `Grey5` | `0xFF9F9F9F` | `rgba(159, 159, 159, 1.0)` | ![](https://placehold.co/40x20/9F9F9F/9F9F9F) |
| `Grey6` | `0xFFBFBFBF` | `rgba(191, 191, 191, 1.0)` | ![](https://placehold.co/40x20/BFBFBF/BFBFBF) |
| `Grey7` | `0xFFDFDFDF` | `rgba(223, 223, 223, 1.0)` | ![](https://placehold.co/40x20/DFDFDF/DFDFDF) |
| `Red` | `0xFFFF0000` | `rgba(255, 0, 0, 1.0)` | ![](https://placehold.co/40x20/FF0000/FF0000) |
| `Red1` | `0xFF3F0000` | `rgba(63, 0, 0, 1.0)` | ![](https://placehold.co/40x20/3F0000/3F0000) |
| `Red2` | `0xFF7F0000` | `rgba(127, 0, 0, 1.0)` | ![](https://placehold.co/40x20/7F0000/7F0000) |
| `Red3` | `0xFFBF0000` | `rgba(191, 0, 0, 1.0)` | ![](https://placehold.co/40x20/BF0000/BF0000) |
| `Green` | `0xFF00FF00` | `rgba(0, 255, 0, 1.0)` | ![](https://placehold.co/40x20/00FF00/00FF00) |
| `Green1` | `0xFF003F00` | `rgba(0, 63, 0, 1.0)` | ![](https://placehold.co/40x20/003F00/003F00) |
| `Green2` | `0xFF007F00` | `rgba(0, 127, 0, 1.0)` | ![](https://placehold.co/40x20/007F00/007F00) |
| `Green3` | `0xFF00BF00` | `rgba(0, 191, 0, 1.0)` | ![](https://placehold.co/40x20/00BF00/00BF00) |
| `Blue` | `0xFF0000FF` | `rgba(0, 0, 255, 1.0)` | ![](https://placehold.co/40x20/0000FF/0000FF) |
| `Blue1` | `0xFF00003F` | `rgba(0, 0, 63, 1.0)` | ![](https://placehold.co/40x20/00003F/00003F) |
| `Blue2` | `0xFF00007F` | `rgba(0, 0, 127, 1.0)` | ![](https://placehold.co/40x20/00007F/00007F) |
| `Blue3` | `0xFF0000BF` | `rgba(0, 0, 191, 1.0)` | ![](https://placehold.co/40x20/0000BF/0000BF) |
| `Yellow` | `0xFFFFFF00` | `rgba(255, 255, 0, 1.0)` | ![](https://placehold.co/40x20/FFFF00/FFFF00) |
| `Magenta` | `0xFFFF00FF` | `rgba(255, 0, 255, 1.0)` | ![](https://placehold.co/40x20/FF00FF/FF00FF) |
| `Cyan` | `0xFF00FFFF` | `rgba(0, 255, 255, 1.0)` | ![](https://placehold.co/40x20/00FFFF/00FFFF) |
| `Gold` | `0xFFFFD700` | `rgba(255, 215, 0, 1.0)` | ![](https://placehold.co/40x20/FFD700/FFD700) |
| `Orange` | `0xFFFFA500` | `rgba(255, 165, 0, 1.0)` | ![](https://placehold.co/40x20/FFA500/FFA500) |
| `Brown` | `0xFF8B4513` | `rgba(139, 69, 19, 1.0)` | ![](https://placehold.co/40x20/8B4513/8B4513) |
| `Purple` | `0xFF800080` | `rgba(128, 0, 128, 1.0)` | ![](https://placehold.co/40x20/800080/800080) |
| `Pink` | `0xFFFFC0CB` | `rgba(255, 192, 203, 1.0)` | ![](https://placehold.co/40x20/FFC0CB/FFC0CB) |
| `Lime` | `0xFFCCFF00` | `rgba(204, 255, 0, 1.0)` | ![](https://placehold.co/40x20/CCFF00/CCFF00) |
 
---
 
## Example Scripts
 
### Simple Stage Setup
 
```lua
local stageback_img     = "assets/stages/stage/stageback.png"
local stagefront_img    = "assets/stages/stage/stagefront.png"
local stage_light_img   = "assets/stages/stage/stage_light.png"
local stagecurtains_img = "assets/stages/stage/stagecurtains.png"
 
function createPost()
    setupStageObject("stageback",     stageback_img,     -450,  -300, 0.9,        0.9, "view", true)
    setupStageObject("stagefront",    stagefront_img,    -550,   450, 0.9 * 1.1,  0.9, "view", false, "stageback")
    setupStageObject("stage_light",   stage_light_img,  -125,  -400, 0.9 * 1.1,  0.9, "view", false, "stageback")
    setupStageObject("stage_light2",  stage_light_img, -1225,  -400, -0.9 * 1.1, -0.9, "view", false, "stageback")
    setupStageObject("stagecurtains", stagecurtains_img, -1300, -1000, 1.3 * 0.9, 1.3, "view", false)
 
    return Function_Continue
end
 
function setupStageObject(key, img, x, y, scaleX, scaleY, cam, behind, atProgram)
    customBufferNew(key, 1)
    customProgramNew(key, key)
    addTextureToProgram(key, img)
    addProgramToDisplay(key, cam, behind, atProgram)
    customElementNew(key, x, y,
        getTextureCoordinateX(key) * scaleX,
        getTextureCoordinateY(key) * scaleY)
    addElementToBuffer(key, key)
end
```
 
### Animated Element on Beat
 
```lua
local mySprite = "box"
local myBuf    = "myBuffer"
local myProg   = "myProgram"
 
function createPost()
    customBufferNew(myBuf, 64)
    customProgramNew(myProg, myBuf)
    addTextureToProgram(myProg, "images/myTexture.png")
    addProgramToDisplay(myProg, "display")
 
    customElementNew(mySprite, 0, 0, 100, 100, "white")
    screenCenterElement(mySprite, "display", "XY")
    addElementToBuffer(mySprite, myBuf)
    updateElementToBuffer(mySprite, myBuf)
    updateBuffer(myBuf)
 
    return Function_Continue
end
 
function beatHit(beat)
    setElementAngle(mySprite, beat * 15)
    updateElementToBuffer(mySprite, myBuf)
    updateBuffer(myBuf)
 
    return Function_Continue
end
```

### Custom Note Movement — Wave Effect

```lua
function createPost()
    setCustomNoteMoveFormula([[
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    local spacing = 55
    local x = receptorX + (index * spacing)
    local y = receptorY - (diff * scrollSpeed)

    -- Sine wave offset per lane
    local wave = math.sin(diff * 0.005 + index * 0.8) * 8
    x = x + wave

    -- Scale notes as they approach
    local proximity = math.max(0, 1.0 - diff * 0.0002)
    local scale = 0.8 + (proximity * 0.2)

    return x, y, scale, 0, 1.0
end
    ]])
    return Function_Continue
end
```

### Custom Note Movement — Spiral

```lua
function createPost()
    setCustomNoteMoveFormula([[
local centerX = 640
local centerY = 360

function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    local t = math.max(0, math.min(1, diff / 2000))
    local angle = (index * 0.7) + (t * math.pi * 4)
    local radius = 50 + (t * 250)

    local x = centerX + math.cos(angle) * radius
    local y = centerY + math.sin(angle) * radius
    local scale = 0.5 + (t * 0.5)

    return x, y, scale, angle * (180 / math.pi), 1.0
end
    ]])
    return Function_Continue
end
```

### Custom Note Movement — Conditional with Nil Cancellation

```lua
function createPost()
    setCustomNoteMoveFormula([[
function noteFormula(diff, scrollSpeed, receptorX, receptorY, index, type)
    -- Only override movement for note type 1 (e.g. special notes)
    if type ~= 1 then
        return nil  -- fall back to default engine movement
    end

    local x = receptorX
    local y = receptorY - diff

    -- Special notes pulse in scale
    local pulse = 1.0 + math.sin(diff * 0.06) * 0.05
    return x, y, pulse, 0, 1.0
end
    ]])
    return Function_Continue
end
```
 
### Custom Health Bar Colors
 
```lua
function createPost()
    turnOnCustomHealthBarColor()
    setHealthBarColorsLeft({"0xFF0000", "0xFF6666", "0xFF0000"})  -- Red gradient
    setHealthBarColorsRight({"0x0000FF", "0x6666FF", "0x0000FF"}) -- Blue gradient
    return Function_Continue
end
```
 
### Text Visibility Toggle
 
```lua
local textKey = nil
local visible = true

function createPost()
    textKey = "myText"
    customTextNew(textKey, 100, 100, "display", "Press SPACE to hide/show me!", "vcr", "white")
    return Function_Continue
end

function update(deltaTime)
    if keyJustPressed("space") then
        visible = not visible
        if visible then
            customTextShow(textKey)
        else
            customTextHide(textKey)
        end
    end
    return Function_Continue
end
```
 
### Custom Camera Control
 
```lua
function createPost()
    turnOnCustomCamera()
    return Function_Continue
end

function hitNote(pos, index, duration, type, timing, notesInOne)
    if type == 1 then
        setCameraScroll(100, -100)
        addZoom("view", 0.01)
    else
        setCameraScroll(-100, -100)
    end
    return Function_Continue
end
```
 
### Animated Character Setup
 
```lua
local bfKey = nil

function createPost()
    bfKey = getBF()
    preComputeCustomActorSingPoses(bfKey, {"singLEFT", "singDOWN", "singUP", "singRIGHT"})
    playCustomActorAnimation(bfKey, "idle", true)
    return Function_Continue
end

function hitNote(pos, index, duration, type, timing, notesInOne)
    playSingIdCustomActorAnimation(bfKey, index, false)
    setCustomActorFinishAnim(bfKey, "idle")
    return Function_Continue
end
```
 
### Strumline — Third Strumline with Character

```lua
local thirdX, thirdY = 0, 0   -- remembered placement (pausePost re-asserts it)

function createPost()
    -- Append the third strumline (id must equal getStrumlineCount()).
    addStrumline(2, 320.5, 40, "default")

    -- Route type-2 notes to it. Identity mapping: works out of the box,
    -- because engine routing is `type % strumlineCount` (2 % 3 = 2).
    assignNoteTypeToStrumline(2, 2)

    -- Floats all the way: exact centering, no flooring (sub-pixel on the
    -- GPU with INTEGRATION.md Patch 7, whole-pixel truncation without).
    local gap = getStrumlineGap(2)
    local spread = gap * (getStrumlineMania(2) - 1)
    thirdX = screenWidth * 0.5 - spread * 0.5
    thirdY = 40
    setStrumlinePos(2, thirdX, thirdY)

    -- Auto-hit lanes drain health like the opponent's lane: opt out.
    setHealthLossMult(2, 0)
    setDefaultCameraPosition(2, 0, 0)

    -- The third character
    customActorNew("duetChar", "view", "duetCharTag", "gf", 512, 130, 24)
    addCustomActor("duetChar")
    preComputeCustomActorSingPoses("duetChar",
        {"singLEFT", "singDOWN", "singUP", "singRIGHT"})
    return Function_Continue
end

-- Pause survival: the engine's pause resets every strumline to the vanilla
-- slot formula (off-screen for lane 2) and nothing re-asserts it while
-- paused — put it back. (Defining your own pausePost opts you out of the
-- component's automatic guard, so do the work yourself. Patch 6 fixes it
-- engine-side.)
function pausePost()
    setStrumlinePos(2, thirdX, thirdY)
    return Function_Continue
end

function hitNote(pos, index, duration, type, timing, notesInOne)
    if type == 2 then
        playSingIdCustomActorAnimation("duetChar", index, false)
        setCustomActorFinishAnim("duetChar", "danceLeft")
        -- Mask the engine's player sing on custom types (see INTEGRATION.md
        -- Patch 3 — with it, custom lanes drive no built-in character).
        playCustomActorAnimation(getPlayer(), "idle", true)
    end
    return Function_Continue
end
```

Full runnable demos ship next to this documentation, in `lua-examples/`: `mania_swap_demo.lua`, `layout_tuner_demo.lua`, `arrow_waver_demo.lua`, `third_strumline_demo.lua`, plus a `cheatsheet.lua` one-liner reference for all 21 functions.

---

## Noteskin Customization:

That's right, just by these two functions in this lua example:

```lua
function createPost()
    setNoteskinID(1, "defaultcopy")
    setStrumlineNoteskinByID(1, "defaultcopy")
end
```

Strumline ID 1 = default player strumline.

```lua
setNoteskinID(id, value)
-- Changes the noteskin id to a value (e.g. "default2", "defaultcopy", etc).

setStrumlineNoteskinByID(id, value)
-- Changes the strumline's noteskin handle to a value by its id to change the look of it (e.g. "default2", "defaultcopy", etc).
```

 
- Scripts are compiled and executed via **LuaJIT** using the `linc_luajit` bindings. The `#if linc_luajit_funkinview` compile flag must be set for the scripting system to be active.
- All callbacks silently no-op if the corresponding Lua function is not defined in the script.
- Multiple `.lua` files in the chart directory are loaded and called in sequence.
- Returning `Function_Stop` from a callback halts execution of that callback across all subsequent VM instances for that call.
- Stage scripts are loaded from `stages/<stageName>.lua` relative to the chart root.
- Always call `updateElementToBuffer` followed by `updateBuffer` after modifying a sprite's properties, or changes will not appear on screen.
- Programs are **automatically removed from their parent displays** when the scripting system is disposed. You do not need to call `removeProgramFromDisplay` in your `dispose` callback unless you want to detach a program earlier during gameplay.
- Score, miss, and combo manipulation functions accept `Int` values.
- `resetCombo()` is a convenience wrapper that sets the combo to `0` immediately.
- `addDeath()` increments the engine's death counter. This is tracked separately from the automatic increment during a game over sequence.
- The Actor API uses **String Keys** to reference actors. Vanilla actors (Boyfriend, Girlfriend, Dad) are automatically registered with internal keys (`FV_BF_099`, `FV_GF_099`, `FV_OP_099`).
- Built-in HUD text elements (`getScoreText()` and `getWatermarkText()`) are automatically managed by the engine and should not be manually disposed.
- Use `customTextHide` and `customTextShow` (or `hideText`/`showText`) to toggle text element visibility efficiently.
- Health bar color functions expect arrays of 3-6 hex color strings for smooth gradient interpolation.
- Custom camera control must be enabled with `turnOnCustomCamera()` before camera manipulation functions will have effect.
- The note movement formula VM is **isolated** from the main script VMs. It has no access to FunkinView callbacks or global variables — only the 6 arguments passed to `noteFormula` and standard Lua libraries (`math`, `string`, `table`, etc.). Use `math.sin(x)`, not bare `sin(x)`.
- The note movement formula string is compiled **once** on `setCustomNoteMoveFormula`. Changing the source string recompiles automatically; identical strings are skipped.
- Returning `nil` from any slot of `noteFormula`'s 5 return values discards the entire result for that note and falls back to default engine movement for that frame.

- Strumline ids are 0-based: `0` = opponent, `1` = player, `2`+ = strumlines appended by `addStrumline` (append-only — the passed id must equal `getStrumlineCount()`).
- `changeStrumlineMania` can only shrink a strumline below the chart's absolute mania (the ceiling from the song metadata, `getAbsoluteMania()`). Both shrinking and growing keep the GPU receptor buffer in sync — no ghost arrows, no invisible arrows.
- Strumline functions require the note system: call them from `createPost` or later. During `create` they log an error and return `Function_Stop` (getters return `0`).
- Extra strumlines added via `addStrumline` auto-hit like the opponent's lane, take no keybinds, and their scripted position is re-asserted by the component after engine resets (seeks / downscroll toggles / pauses) so they can't be flung off-screen.
- Identity note-type mappings (`assignNoteTypeToStrumline(2, 2)`) route out of the box via the engine's `type % strumlineCount` routing; arbitrary mappings (e.g. type 5 → strumline 2) need the INTEGRATION.md patches, which all funnel into `CustomStrumlineComponent.laneForType()`.
- Auto-hit (non-playable) lanes drain health exactly like the opponent's lane — neutralize that per lane with `setHealthLossMult(lane, 0)`.
- Arrow offsets (x/y deltas and local rotation) are transient: re-apply them per frame when animating arrows, and use `resetStrumlineArrowOffsets(id)` to restore a strumline's layout.
- With a custom note formula active (`setCustomNoteMoveFormula`), movement LUTs bake receptor positions — position/gap/mania changes rebuild them automatically; for per-frame per-arrow animation under an active formula, prefer doing the per-lane motion inside `noteFormula` instead.
