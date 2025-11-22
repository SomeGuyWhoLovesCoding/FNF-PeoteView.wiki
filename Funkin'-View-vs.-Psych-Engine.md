# Inputs

Okay, so the difference is obviously miniscule apart from the main loop psych engine used, considering the fact it also didn't utilize literally modifying lime to make a fork like funkin' view did.

Anyway, inputs are better on funkin' view no matter the framerate. It only depends on whatever keyboard you use by now (which is literally negligable meaning it doesn't count). The main loop in funkin' view is operationg on not one loop, but also a sub-loop dedicated to inputs and audio time.

# Note System

Unlike psych engine, funkin' view utilizes the use of note pooling, as well as the addition of note types barely possible to be compatible with it, as long as you do it correctly, as said in the upcoming noteskin editor. Anyway, not much to talk about, but all I can say is that you obviously stream each internal note, which creates a said "POD" (Plain Old Data) object (to put or reuse in the pool).

# Chart Format

It's binary, and it's obvious. It can also stream, which funkin' view utilizes. Again, not much to say, but the chart format is one that isn't one file per difficulty, which isn't unique to the game, as codename engine I think utilizes a multi-file chart format too with its "meta.json", the same thing funkin' view uses (coincidentally), but in a totally different structure.

# Characters

Character editor is not too long, but surely don't feel like making it.

But, psych engine has a working character editor since the early days of FNF vanilla, where you press 8 to access it.

# Audio Systen (ft. Music time)

Obvious. Flixel's sound engine uses OpenFL's audio system based off lime's which uses the same 20ms granularity of audio time, which (if you didn't know already) OpenAL uses by default, while funkin' view utilizes a custom extern for miniaudio as an audio system (currently unfinished as of now).

# Main Menu

On Psych Engine, the main menu is a separate `FlxState`, while in Funkin' View, the menu is roughly the same, but now with most menus following it being played out as a sub-menu that you later enter while in the pause screen, and is planned to have a title screen built into it as the first part.

# Credits Menu

Well, it's obvious. Psych Engine has a separate `FlxState` for it, while on funkin' view, the credits menu is also planned to be a sub-menu in the main menu, being a clone of the freeplay menu but with alternate code and different functionality (as intended), because god knows how lazy the main programmer of vanilla fnf was at the time.

# Main Loop

If you didn't know, Psych Engine runs at 64fps. Yeah, that's what happens with a millisecond-precise main loop. But on the other hand, funkin' view uses a micro-second precise main loop (except if you're on windows, 0.5ms precise main loop at minimum with a high-resolution waitable timer utilized since windows 10 ver. 1803+).

# Conclusion

That was it. I have literally nothing else to say, but hope you genuinely enjoyed reading this.