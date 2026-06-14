> [!NOTE] This document was generated via claude sonnet 4.6 (and later deepseek or qwen) and is a work in progress. Things may change in the future.
 
# FunkinView Lua Scripting
 
A LuaJIT-powered scripting layer for **Funkin' View** that lets chart creators hook into gameplay events, create custom visual elements, and manipulate the playfield at runtime.

Refer to [<img width="20" height="20" alt="image" src="https://github.com/user-attachments/assets/3b7962f0-495d-4d94-92ba-c04b6f05977b" /> Progamming in Lua](https://www.lua.org/pil/cover.html) to learn the basics of the Lua scripting language.
 
---
 
## Architecture Overview
 
The system is composed of two main lua classes:
 
| Class | Responsibility |
|---|---|
| `FunkinViewLua` | Top-level manager. Loads `.lua` files, routes function calls to all active VM instances. |
| `FunkinViewLuaScript` | Wraps a single Lua VM (`llua.State`). Handles callback registration. |
 
Components are attached to each `FunkinViewLua` instance and extend the base class `LuaComponentObject`, which provides shared access to the `FunkinViewLua` instance and its associated `PlayField`:
 
### `LuaComponentObject`
 
| Member | Type | Description |
|---|---|---|
| `parent` | `FunkinViewLua` | The owning `FunkinViewLua` instance. |
| `playField` | `PlayField` | The `PlayField` associated with `parent`. Resolved from `parent.parent` in the constructor. |
| `new(parent)` | Constructor | Initialises `parent` and resolves `playField` from `parent.parent`. |
| `addCallbacksList(vm)` | Method | Override in subclasses to register callbacks and variables on a `FunkinViewLuaScript` VM. No-op in base. |
| `dispose()` | Method | Nulls out `parent` and `playField`. Always call `super.dispose()` in subclasses. |
 
The three main components registered on each `FunkinViewLua` instance all extend `LuaComponentObject`:
 
| Class | Responsibility |
|---|---|
| `CustomLuaSpriteComponent` | Exposes sprite/text/program/buffer APIs to Lua scripts. |
| `CustomPlayFieldComponent` | Exposes `PlayField` component APIs to Lua scripts. |
| `CustomAnimationComponent` | Exposes animated sprite (`Actor`) APIs to Lua scripts. |
 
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
| `createPost()` | — | Called after the playfield finishes initializing. **Recommended entry point for stage setup.** |
| `update(deltaTime)` | `deltaTime: Float` | Called every frame before gameplay logic updates. |
| `updatePost(deltaTime)` | `deltaTime: Float` | Called every frame after gameplay logic updates. Also callable as `postUpdate`. |
| `render()` | — | Called every render frame. |
| `renderPost()` | — | Called after the render pass. Also callable as `postRender`. |
| `dispose()` | — | Called when the playfield begins tearing down. |
| `disposePost()` | — | Called after disposal is complete. Also callable as `postDispose`. |
 
### Song Events
 
| Function | Arguments |
|---|---|
| `startSong(title, difficulty)` | `title: String`, `difficulty: String` |
| `startSongPost(title, difficulty)` | Also callable as `postStartSong`. |
| `stopSong(title, difficulty)` | `title: String`, `difficulty: String` |
| `stopSongPost(title, difficulty)` | Also callable as `postStopSong`. |
| `startCountdown(title, difficulty)` | — | Called once before countdown, before `createPost`. add a `return Function_Stop` to stop the countdown so you're able to create story cutscenes. |
 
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
| `version` | `String` | The current engine version string. |
| `modFolder` | `String` | Path to the active mod/custom asset folder. Alias of `currentModDirectory`. |
| `currentModDirectory` | `String` | Path to the current mod/custom asset directory. |
 
#### Song / Chart
 
| Variable | Type | Description |
|---|---|---|
| `songName` | `String` | The display song name (respects any custom name override). |
| `loadedSongName` | `String` | The raw song name from the chart header. |
| `chartPath` | `String` | The directory path of the loaded chart. |
| `songLength` | `Float` | Total length of the song in milliseconds. |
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
| `bpm` | `Float` | The conductor's current live BPM. |
| `crochet` | `Float` | Duration of one beat in milliseconds. |
| `stepCrochet` | `Float` | Duration of one step in milliseconds. |
| `measureCrochet` | `Float` | Duration of one measure in milliseconds. |
| `curStep` | `Float` | The conductor's current step counter. |
| `curBeat` | `Float` | The conductor's current beat counter. |
| `curMeasure` | `Float` | The conductor's current measure counter. |
 
#### Score / Gameplay State
 
| Variable | Type | Description |
|---|---|---|
| `score` | `Int128` | The player's current score. |
| `misses` | `Int128` | The player's current miss count. |
| `combo` | `Int128` | The player's current combo. |
| `deaths` | `Int` | The number of times the player has died (`deathCounter`). |
| `totalNotesHit` | `Int64` | Accuracy numerator — total weighted notes hit (`accuracy.left`). |
| `totalPlayed` | `Int64` | Accuracy denominator — total weighted notes played (`accuracy.right`). |
| `inGameOver` | `Bool` | Whether the field is currently in the game over sequence (`field.isInGameOver`). |
| `botPlay` | `Bool` | Whether bot play is enabled. |
| `practice` | `Bool` | Whether practice mode is enabled. |
 
#### Screen / Settings
 
| Variable | Type | Description |
|---|---|---|
| `screenWidth` | `Int` | The current render width of the game window. |
| `screenHeight` | `Int` | The current render height of the game window. |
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
 
Actors are animated sprites managed by the `CustomAnimationComponent`. The API uses **String Keys** to reference actors. When you create or retrieve an actor, you get a string identifier which you then pass to all subsequent manipulation functions. This avoids the complexity of passing Haxe objects through the `linc_luajit` boundary while maintaining high performance via an optimized internal `FakeStringMap`.

#### Retrieving Actors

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
-- actorType:  String
-- actorChar:  String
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
getCustomActorPosAngle(actorName) --> Float
 
setCustomActorFPS(actorName, fps)
getCustomActorFPS(actorName) --> Float
 
getCustomActorTag(actorName) --> String
getCustomActorDisplay(actorName) --> Dynamic
 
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
-- toDisplay:    String  — a PlayField field name to track (e.g. "score", "combo", "accuracy")
-- text:         String  — the format string displayed (use markers for styled sections, see below)
-- font:         String  (default: "vcr")
-- color:        String  (default: "white")
-- outlineSize:  Int     (default: 0)
-- outlineColor: String  (default: "black")
 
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
 
-- Visibility
hideText(textElem)
showText(textElem)
 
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
-- Text string uses markers as delimiters.
-- "#!#" means: '#' toggles the red color, '!' is literal content, '#' toggles it off.
customTextNew("myText", 0, 0, "display", "#Hello# ^World^", "vcr", "white")
 
setTextFormatMarkerPairs("myText", {
    { marker = "#", color = "0xffff0000" },                          -- red
    { marker = "^", color = "0xff00ddff", outlineColor = "black", outlineSize = 2.0 }  -- cyan with outline
})
 
screenCenterText("myText", "XY")
```
 
In this example, the word `Hello` renders in red and `World` renders in cyan with a black outline.
 
---
 
### PlayField Functions
 
These functions are provided by `CustomPlayFieldComponent` and expose gameplay-level controls to Lua scripts.
 
```lua
getProperty(name) --> Dynamic
-- Returns the value of a named property on the PlayField instance via reflection.
-- name: String
 
setProperty(name, value)
-- Sets a named property on the PlayField instance via reflection.
-- name:  String
-- value: Dynamic
 
loadSong(songDir)
-- Exits the current state and loads a new song by directory path.
-- songDir: String
 
triggerEvent(name, values)
-- Triggers a named chart event. (WIP — currently a no-op stub.)
-- name:   String
-- values: Array<String>
 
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
 
getAccuracyString() --> String
-- Returns a formatted accuracy string from the Accuracy object.
 
healthGainMult(lane) --> Float
-- Returns the health gain multiplier for the given lane index.
-- lane: Int
 
healthLossMult(lane) --> Float
-- Returns the health loss multiplier for the given lane index.
-- lane: Int
 
setHealthGainMult(lane, value) --> Float
-- Sets the health gain multiplier for the given lane index to a specific value.
-- lane: Int
-- value: Float
 
setHealthLossMult(lane, value) --> Float
-- Sets the health loss multiplier for the given lane index to a specific value.
-- lane: Int
-- value: Float
 
-- Score manipulation
addScore(value)
-- Adds an integer value to the current score.
-- value: Int64
 
addMisses(value)
-- Adds an integer value to the current miss counter.
-- value: Int64
 
addCombo(value)
-- Adds an integer value to the current combo.
-- value: Int64
 
resetCombo()
-- Resets the combo counter to 0.
 
addDeath()
-- Increments the death counter by 1.
 
addZoom(fromDisplay, value)
-- Adds zoom from a specific camera.
-- `fromDisplay` can be either `view`, or `display`.
-- value: Int64
 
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
-- camera: String (can be `view` or `display`)
-- x, y:   Float
```
 
turnOnCustomCamera() --> Bool
-- Toggles the ability to control the camera however you please/
 
turnOffCustomCamera() --> Float
-- The opposite of that.

setDefaultCameraPosition(lane, value)
-- Sets the camera position for the default camera position relative to the current lane you hit your note on.
 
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
 
This example shows the typical pattern for building a stage in `createPost`. A local helper function (`setupStageObject`) is used to bundle the boilerplate of creating a buffer, program, texture, and element into a single call.
 
```lua
local stageback_img     = "assets/stages/stage/stageback.png"
local stagefront_img    = "assets/stages/stage/stagefront.png"
local stage_light_img   = "assets/stages/stage/stage_light.png"
local stagecurtains_img = "assets/stages/stage/stagecurtains.png"
 
function createPost()
    -- Static background layers
    setupStageObject("stageback",     stageback_img,     -450,  -300, 0.9,        0.9, "view", true)
    setupStageObject("stagefront",    stagefront_img,    -550,   450, 0.9 * 1.1,  0.9, "view", false, "stageback")
 
    -- Lighting and curtains
    setupStageObject("stage_light",   stage_light_img,  -125,  -400, 0.9 * 1.1,  0.9, "view", false, "stageback")
    setupStageObject("stage_light2",  stage_light_img, -1225,  -400, -0.9 * 1.1, -0.9, "view", false, "stageback")
    setupStageObject("stagecurtains", stagecurtains_img, -1300, -1000, 1.3 * 0.9, 1.3, "view", false)
 
    return Function_Continue
end
 
-- Helper: creates a buffer, program, texture, and sprite element in one call.
-- scaleX/scaleY are multiplied against the texture's native pixel dimensions.
-- Pass a negative scale to flip the image on that axis.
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
 
function dispose()
    -- Programs are removed from their displays automatically on dispose,
    -- so explicit removeProgramFromDisplay calls are not required here.
    -- Only needed if you want to detach a program earlier during gameplay.
    return Function_Continue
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
 
function dispose()
    -- Programs are automatically removed from displays on dispose.
    -- removeProgramFromDisplay(myProg, "display") is not required.
    return Function_Continue
end
```
 
### Styled Multiline Text
 
```lua
function createPost()
    customTextNew("info", 20, 20, "display", 
        "#Title#\n^Subtitle^\n\nDescription line 1\nDescription line 2", 
        "vcr", "white", 1, "black")
    
    -- Configure text layout
    setTextMultiline("info", true)
    setTextAlignment("info", "CENTER")
    setTextSpacerPercent("info", 1.5)  -- 150% line spacing
    
    -- Apply marker formatting
    setTextFormatMarkerPairs("info", {
        { marker = "#", color = "gold", outlineColor = "black", outlineSize = 2.0 },
        { marker = "^", color = "cyan", outlineSize = 1.0 }
    })
    
    screenCenterText("info", "XY")
    
    return Function_Continue
end
```
 
### Inline-Styled Text
 
```lua
function createPost()
    customTextNew("label", 0, 0, "display", "#Score:# ^{value}^", "vcr", "white")
    setTextFormatMarkerPairs("label", {
        { marker = "#", color = "0xffffcc00" },                                   -- gold label
        { marker = "^", color = "0xffffffff", outlineColor = "black", outlineSize = 1.5 } -- white value with outline
    })
    screenCenterText("label", "X")
    setTextPos("label", getTextPosX("label"), 40)
 
    return Function_Continue
end
 
function dispose()
    -- text elements are cleaned up automatically, but you can hide them early:
    hideText("label")
    return Function_Continue
end
```
 
### Cancelling a Miss
 
Returning `Function_Continue` from `missNote` cancels the miss — no health loss, no score penalty, no combo break.
 
```lua
function missNote(pos, index, duration, type, notesInOne)
    -- Cancel the miss entirely.
    return Function_Continue
end
```
 
To allow the miss to proceed normally, return nothing or omit the return:
 
```lua
function missNote(pos, index, duration, type, notesInOne)
    trace("player missed at " .. pos)
    -- No return — miss applies normally.
end
```
 
### Manipulating Score and Combo
 
```lua
function hitNote(pos, index, duration, type, timing, notesInOne)
    -- Award bonus points for early/late judgement windows
    if timing < 0.05 then
        addScore(100)  -- extra points for a "Sick" hit
        addCombo(1)
    end
    return Function_Continue
end

function missNote(pos, index, duration, type, notesInOne)
    -- Penalise misses more harshly
    addMisses(1)      -- increments the miss counter (in addition to the default increment)
    resetCombo()      -- force combo reset to 0
    -- No return — miss applies normally with the extra penalty above.
end

function gameOver()
    -- Track game overs
    addDeath()
    -- deathCounter was already incremented by the engine; this tracks extra metadata
    trace("Player died! Total deaths: " .. deaths)
    return Function_Continue
end
```
 
---

### Animated Character Setup (String Keys)

This example demonstrates how to retrieve the vanilla Boyfriend actor's string key, precompute its sing poses, and trigger animations when notes are hit.

```lua
-- Store the actor's string key at the file scope so we don't have to look it up every frame
local bfKey = nil

function createPost()
    -- Get the vanilla Boyfriend's string key
    bfKey = getBF()
    
    -- Precompute sing poses for the standard 4-direction animations
    preComputeCustomActorSingPoses(bfKey, {"singLEFT", "singDOWN", "singUP", "singRIGHT"})
    
    -- Play the idle animation, looping
    playCustomActorAnimation(bfKey, "idle", true)

    return Function_Continue
end

function hitNote(pos, index, duration, type, timing, notesInOne)
    -- Play the corresponding sing animation based on the note index (0-3)
    playSingIdCustomActorAnimation(bfKey, index, false)
    
    -- Set the idle animation to return to once the sing animation finishes
    setCustomActorFinishAnim(bfKey, "idle")

    return Function_Continue
end

function dispose()
    return Function_Continue
end
```

### Utilizing Custom Camera Functionality

```lua
function missNote(notePos, index, duration, type, notesInOne)
    endSong() -- end the song on miss :trollface:
end

function hitNote(notePos, index, duration, type, notesInOne)
    if type == 1 then
        --addZoom("view", 0.01)
        setCameraScroll(100, -100) -- this is what sets the camera position to smoothly turn to it
        --setCameraFollowPoint(100, 0)
    else
        setCameraScroll(-100, -100)
        --setCameraFollowPoint(-100, 0)
    end
end

function startCountdown(songName, difficulty)
    --return Function_Stop -- uncomment this to stop the countdown. you're still able to pause though, unless you're in a cutscene, in which you have to make sure to call `startCountdown()` afterwards.
end

function createPost()
    turnOnCustomCamera() -- toggle the ability to do whatever you want with the camera, whether if it's to move it around or have it follow a character upon render.

end
```
 
## Notes
 
- Scripts are compiled and executed via **LuaJIT** using the `linc_luajit` bindings. The `#if linc_luajit_funkinview` compile flag must be set for the scripting system to be active.
- All callbacks silently no-op if the corresponding Lua function is not defined in the script.
- Multiple `.lua` files in the chart directory are loaded and called in sequence.
- Returning `Function_Stop` from a callback halts execution of that callback across all subsequent VM instances for that call.
- Stage scripts are loaded from `stages/<stageName>.lua` relative to the chart root.
- Always call `updateElementToBuffer` followed by `updateBuffer` after modifying a sprite's properties, or changes will not appear on screen.
- Programs are **automatically removed from their parent displays** when the scripting system is disposed. You do not need to call `removeProgramFromDisplay` in your `dispose` callback unless you want to detach a program earlier during gameplay.
- Score, miss, and combo manipulation functions accept `Int64` values. Large values are supported.
- `resetCombo()` is a convenience wrapper that sets the combo to `0` immediately. Use it alongside `addCombo` for fine-grained combo control.
- `addDeath()` increments the engine's death counter. This is tracked separately from the automatic increment during a game over sequence — call it manually in `gameOver` or other callbacks to track additional death metadata.
- The Actor API uses **String Keys** to reference actors. This avoids the complexity of passing Haxe objects through the `linc_luajit` boundary and utilizes a highly optimized `FakeStringMap` under the hood for excellent performance.
- When using `customActorNew`, the first argument is your custom string key. You must use this exact same key for all subsequent actor manipulation functions.
- Text elements support multiline rendering with configurable alignment and line spacing. Use `setTextMultiline`, `setTextAlignment`, and `setTextSpacerPercent` to control text layout.