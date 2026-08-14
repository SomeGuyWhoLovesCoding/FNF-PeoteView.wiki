Refer to [**Lua Scripting API**](https://github.com/SomeGuyWhoLovesCoding/FNF-PeoteView/wiki/Lua-Scripting-API) for this page's gameplay api.

Here's what I did to make gameplay feel as smooth as possible:

***

- Multithreading — I'm not kidding. There's a dedicated background thread for audio processing, chart loading, and even keyboard inputs (if you're on pc). This ensures you don't stall the main thread if at all.

- SIMD — I know it's gonna sound crazy, but I actually utilized it for audio mixing and conversion functions inside stb_vorbis to ensure overhead is minimal.

- Static Buffer and Program — To be honest, this is obvious. This ensures loading time is minimal, because program initialization is expensive as it has to compile its shader for it to render.

- `@:struct` look at the [api](https://haxe.org/manual/cr-metadata.html#:~:text=java%2C%20cs-,%40%3Astruct,-Marks%20a%20class). This should make it so GC doesn't know it exists. It also benefits from both targets (thankfully) as they're helpful to the environment.

- Note hiterg is now just binary search, making it officially the fastest fnf note hitreg ever. I'm not even joking. It's just latency from the monitor now (the visual). That's litearlly it.