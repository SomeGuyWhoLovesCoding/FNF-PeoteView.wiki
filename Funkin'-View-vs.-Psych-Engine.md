# Funkin' View vs. Psych Engine — Updated

This page compares Funkin' View (FV) to Psych Engine and documents the recent changes in Funkin' View. It focuses on architecture, feature differences, chart/audio formats, performance choices, modding APIs, and migration notes.

Summary
- Funkin' View is a high-performance, Peote-View + Lime-based rewrite of Friday Night Funkin' focusing on latency, deterministic chart/audio handling, and a flexible note/noteskin system for modders.
- While Psych Engine is a mature, feature-rich Haxe/OpenFL engine with many community tools, Funkin' View aims to be a low-latency, modder-friendly alternative with different architectural priorities (custom chart/cbin format, lock-free audio, advanced rendering optimizations).

What's new (high-level)
- New lock-free, high-precision audio core (miniaudio integration + custom buffering) for consistent low-latency playback and improved sample handling.
- Chart format and tooling: an 8-byte-per-note CBIN/CBIN-like chart format with 40-bit fixed-point position (50 ns precision), 12-bit duration, compact type/index/lane fields; continued work on a universal chart converter (multi-format support).
- Lua scripting integration using a dedicated linc_luajit fork (linc_luajit_funkinview) with a LuaScript wrapper and plugin callbacks to control notes, noteskins, and custom formulas at runtime.
- Note system API improvements: Noteskin Manager, per-strumline noteskin assignment, custom note movement formulas, and a CustomNoteUtilsComponent exposing runtime Lua callbacks.
- Asset compression pipeline: ASTC + BC7 encoding + LZ4 wrappers (.fvlza, .fvlzbc), automatic detection/fallback, and tooling to encode images during asset builds.
- Rendering and performance flags enabled by default for faster draws on supported hardware: uniform buffers, instanced drawing, VAOs, and a custom display system through Peote-View.
- Build-time profiling and telemetry hooks (Tracy, telemetry defines) for profiling when enabled.
- Several utility and tooling enhancements (chart converter tooling, encoders, memory/tracking utils).
- Options & defaults updated and expanded (antialiasing, downscroll, HUD toggles, healthbar smoothing, notesplash flags, etc.)

Architecture & design differences
- Rendering:
  - FV uses Peote-View + Lime for rendering with optimizations like instanced drawing and uniform buffers where available.
  - Psych Engine is OpenFL-based—both have different rendering stacks; FV's stack focuses on lower-level control and explicit GPU optimizations.
- Audio:
  - FV includes a custom miniaudio-based engine with a lock-free triple-buffered sliding window and atomic communication for the audio callback. It targets sample-accurate timing improvements and reduced jitter.
  - FV's audio pipeline uses a buffer scheme designed for reduced latency and stable seeking behavior.
- Chart format:
  - FV: compact binary format (8 bytes/note) with fixed-point position, designed for precision and performance (fast memory-mapped reads via hxcpp/HL externs).
  - Psych: different chart formats (JSON/other); FV provides/converges on converters to import common formats into its CBIN format.
- Modding API:
  - FV exposes a Lua scripting bridge (optional) and components for runtime manipulation (noteskin assignment, custom formulas, strumline controls).
  - This enables script-driven effects similar to Psych Engine’s event/action system but with different integration points and trade-offs.

Chart format (short)
- Each note: 8 bytes
  - Position: 40-bit fixed-point (50 ns precision)
  - Duration: 12-bit integer (4 ms granularity)
  - Index: 4-bit
  - Type: 5-bit
  - Lane: 2-bit
- Header: text-based metadata (Title, Artist, BPM, Speed, Time signature, Stage, Instrumental/Voices path, Characters, Cam/Pos, Difficulty)
- Multi-chart and CBIN tooling: FV supports single and multichart modes; the converter and writer produce sorted CBIN files for efficient streaming.

Lua integration & scripting
- Lua support is optional (enabled via linc_luajit_funkinview).
- Key components:
  - FunkinViewLuaScript: manages Lua state and callbacks.
  - CustomNoteUtilsComponent: exposes callbacks such as:
    - setCustomNoteMoveFormula(script)
    - resetCustomNoteMoveFormula()
    - setNoteskinID(id, value)
    - setStrumlineNoteskinByID(id, value)
- Scripts can register callbacks, set global variables, and control note movement formulas and noteskins at runtime — enabling per-song or per-mod scripting.

Audio engine details
- Custom miniaudio integration with:
  - Lock-free architecture and triple buffering designed to be wait-free in the audio callback.
  - SIMD mixing helpers when SSE is available.
  - Audio constants tuned for low-latency playback (44.1kHz default, configurable).
  - Improved stb_vorbis handling and seeking fixes for OGGs.
  - Further sample-accurate time retrieval improvements (sample-esque accuracy & timestamp-driven interpolation)

Assets & encoder pipeline
- ASTC + BC7 off-line asset encoders:
  - Outputs: .fvlza (ASTC LZ4 KTX payload), .fvlzbc (BC7 LZ4 DDS payload).
  - On desktop BC7 is attempted first; ASTC used where supported (Android / GL extension KHR_texture_compression_astc_ldr).
  - Encoder uses multithreaded BC7 encoder with atomic work stealing.
- Hash-based caching: FV uses hash-encoded marker files to skip re-encoding unchanged images.
- Build assets pipeline is available to compress PNGs to FV compressed textures automatically.

Performance & build flags
- Default project flags enable:
  - peoteview_uniformbuffers
  - peoteview_instancedrawing
  - peoteview_vertexarrayobjects
  - peoteview_customdisplay
- Profiling flags available (enable FV_PROFILE to activate Tracy/telemetry).
- HXCPP flags tuned for low-latency behavior and large memory blocks when needed (HXCPP_GC_BIG_BLOCKS, HXCPP_GC_DYNAMIC_SIZE, etc.).

Controls, options & defaults
- The default options JSON includes toggles for Antialiasing, Downscroll, Hide HUD, Note Splashes, Smooth Healthbar, etc.
- Controls system expects input2action integration for flexible bindings.
- Options are stored in assets/data/options/default.json (expandable).

Compatibility & requirements
- Haxe and Lime (recommend: Lime develop/8.4.0 or newer for optimal compatibility).
- Peote-View, Format, Input2Action libraries.
- Optional: linc_luajit_funkinview for Lua scripting features.
- Special builds: FV uses a specialized linc_luajit fork and a specialized hxcpp in some builds (see README/build instructions).
- Backwards compatibility: FV maintains conditional compatibility with older Lime versions via the LIME_840 define when needed.

How to build (quick)
1. Install Haxe.
2. Recommended library commands (examples):
   - haxelib git hxcpp https://github.com/SomeGuyWhoLovesCoding/hxcpp-sgwlfnf.git
   - haxelib git lime https://github.com/openfl/lime.git develop
   - haxelib install format
   - haxelib git linc_luajit_funkinview https://github.com/SomeGuyWhoLovesCoding/linc_luajit_funkinview.git
3. Build using your normal Haxe/Lime workflow (project.xml contains defines and flags).

Migration notes from Psych Engine
- Charts: convert Psych Engine/JSON charts using FV’s chart converter to get CBIN files.
- Noteskins: FV supports per-notetype noteskin IDs; you may need to remap or repackage noteskins for FV’s assets format.
- Scripts/events: Psych Engine events will need to be reimplemented in FV Lua or native components — FV gives script hooks but not a 1:1 event model.

Troubleshooting & known issues
- AMD GPUs: Some users may encounter instability on certain AMD GPU drivers — test with the latest stable action build before reporting bugs.
- Miniaudio seeking: Seeking/backwards seeking has improved but sample-accurate timing work remains a TODO.
- If the wiki update fails or a build fails, check project defines (FV_PROFILE, FV_NO_LUA) and the special hxcpp/linc_luajit forks referenced in the README.

Credits & acknowledgements
- FV is based on Peote-View and Lime. Many external libs are used: input2action, format, stb_vorbis, miniaudio, etc.
- Special thanks to contributors and maintainers of supporting libraries and to community collaborators.

Appendix: Useful links
- Repository: https://github.com/SomeGuyWhoLovesCoding/FNF-PeoteView
- Wiki home: https://github.com/SomeGuyWhoLovesCoding/FNF-PeoteView/wiki
- linc_luajit fork: https://github.com/SomeGuyWhoLovesCoding/linc_luajit_funkinview
- Readme and guide files in the repo (see repo root files `readme.md`, `guide.md`)