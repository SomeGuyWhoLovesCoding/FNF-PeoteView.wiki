# Inputs

The visual difference is obviously miniscule apart from the main loop psych engine is run on, considering the fact it also didn't utilize literally forking lime just to fix the issue, as the people behind it just wanted to go easy on it.

While on the other side, funkin' view's inputs perform better no matter the framerate, since its main loop is operating not on one loop, but also sitting below a sub-loop dedicated to inputs and smoothed audio time, within a tick rate of 100us.

The reason why it matters for funkin' view is because it allows for input timestamps precise enough to check if an actual human is playing it. Though, all the input latency is now is the fact you're rendering at your monitor's hz, meaning it's not the frame-based input latency anymore. It's just input-to-photon latency you're experiencing internally. But, it's already enough to still make fnf fun to play.

If you're making a mod with custom input handling or accessibility features, the dedicated input sub-loop (which is actually on the main thread) means lower latency and more predictable behavior across different refresh rates, allowing for certain people to still experience the mod without the cost of input latency being brought over by scripted function calls (if so).

# Note System

Unlike psych engine, which uses a modified version of fnf's og note system, funkin' view makes the use of note pooling (an optimization to improve performance and reduce memory footprint), as well as the continued addition of note types barely possible to be compatible with it, as long as you do it correctly, as quite said in its planned noteskin editor.

# Chart Format

It's binary, and it's obvious.

Along with Funkin' View's note system, is where you internally stream each note, which creates a said "POD" (Plain Old Data) object in the process (to put or reuse in the pool) which is then rendered in the rendering scope. This drastically reduces memory footprint due to the utilization of memory mapped io, or the cheat code to operating systems' default file IO where you use disk power upon doing literally anything to it, which would otherwise decrease performance.

The chart format is one that isn't just a single file per difficulty, which isn't unique to the game, as codename engine already utilizes this same multi-file chart format too with its "meta.json", but as a totally different structure.

# Characters

Psych engine has a working character editor since the early days of FNF vanilla, where you press 8 to access it, while funkin' view plans to have the same thing but probably implemented directly in playfield.

If you need to iterate on character sprites quickly, Psych Engine's in-game editor saves time; funkin' view requires file editing for now, as its character data structure is the exact same but with characters being a separate folder instead of spritesheets being mainly on the images folder and data being on the dedicated characters folder.

# Audio Systen (ft. Music time)

Obvious. Flixel's sound engine uses OpenFL's audio system based off lime's which uses the same 20ms granularity of audio time, which (if you didn't know already) OpenAL uses by default, while funkin' view utilizes a custom extern for miniaudio as an audio system (currently unfinished as of now).

UPDATE SHORTLY AFTER WRITING: The audio track sync issues are present in the original fnf audio system, as it relied on OpenAL and multiple sound objects, which isn't too good for anything really (considering that not too many rhythm games have vocal track support besides fnf). Funkin' View, however, utilizes miniaudio's Simple Sound Mixing and takes it on a whole 'nother level (with music playback rate without changing pitch, courtesy of [signalsmith-stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch/), which was modified to work on the default hxcpp std/c++11.)

# Main Menu

On Psych Engine, the main menu is a separate `FlxState`, while in Funkin' View, the menu is roughly the same, but now with most menus following it being played out as a sub-menu that you later enter while in the pause screen, and is planned to have a title screen built into it as the first part.

# Credits Menu

Well, it's obvious. Psych Engine has a separate `FlxState` for it, while on funkin' view, the credits menu is also planned to be a sub-menu in the main menu, being a clone of the freeplay menu but with alternate code and different functionality (as intended). Oh, and the credits json will also be the exact same, considering how good it is already.

# Main Loop

If you didn't know, Psych Engine runs at 64fps. Yeah, that's what happens with a millisecond-precise main loop. But on the other hand, funkin' view uses a micro-second precise main loop (except if you're on windows, 0.5ms precise main loop at minimum with a high-resolution waitable timer utilized since windows 10 ver. 1803+).

# Conclusion

That was it. I have literally nothing else to say, but hope you genuinely enjoyed reading this.