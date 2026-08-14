Audio Pipeline Implementation (updated)
======================================

Overview
--------
This document describes the audio pipeline used by the engine and documents the recent changes in ma_thing_core.h. The pipeline is triple-buffered, lock-free in hot paths, and uses a background loader thread to prefetch PCM frames. Recent changes improve runtime SIMD dispatch, buffer/worker robustness, seek/start/stop ordering, prediction for playback position, and reduce atomic contention in the audio callback.

Key concepts
------------
- Triple-buffered sliding window per DecoderStream: active, next, loading buffers.
- AsyncLoader worker thread: performs disk/decoder reads into off-thread buffers.
- Audio callback (ma_device) is wait-free and lock-free in hot paths.
- Runtime SIMD dispatch: AVX2 FMA path chosen at startup if supported.
- Most cross-thread state is communicated using std::atomic with explicit memory orders.

New / Notable changes
---------------------

1) Runtime SIMD dispatch
- A runtime dispatcher selects the best mixing routine at startup:
  - g_mix_func is a function pointer used everywhere mixing occurs.
  - init_simd_dispatch() runs at AudioSystem construction and sets g_mix_func to mix_avx2 if the CPU + OS supports AVX2 (and XGETBV OSXSAVE).
  - mix_avx2 uses _mm256_fmadd_ps for fused multiply-add where applicable, falling back to std::fma for the tail. SSE code remains available as mix_simd; scalar fallback still exists.

Why: avoids compile-time-only selection and allows a faster AVX2 path on machines that actually support it (including OS X/Windows state saving checks) while keeping compatibility.

2) Mixing call sites updated to use runtime dispatcher
- All mixing call sites (DecoderStream::readFromBuffer, BackgroundTrack::readFrames, SoundEffectInstance::readFrames) now call g_mix_func(...) instead of compile-time conditional mixes. This gives a single, runtime-dispatched hot-path for mixing.

3) Volume atomics and caching
- MUSIC_MASTER_VOLUME_099 is an std::atomic<double> (master volume).
- readFromBuffer caches master volume per-thread and precomputes per-decoder effective volumes (decoderVolumes * master) to reduce repeated atomic loads & multiplies in the audio callback. This reduces atomic overhead in the hot path.

4) Buffering & Async loading robustness
- DecoderStream asyncState expanded with explicit atomic flags for next/loading/request semantics and pointer fields asyncNextBuffer/asyncLoadingBuffer used by the worker.
- trySwapBuffers carefully adjusts localReadPos to preserve continuity when swapping buffers.
- AsyncLoader:
  - Uses pause/resume signals and a workerIdle flag.
  - waitUntilIdle now waits longer and explicitly checks loadingInProgress flags on streams to avoid races where mid-write buffers could be cleared.
  - The worker loop's idle/yield logic and processed counters were tuned to avoid starvation and tight infinite loops when nothing to do.
  - Two dedicated functions tryLoadNextBuffer and tryLoadLoadingBuffer are used; they atomically acquire loadingInProgress to avoid concurrent fills.

Why: fixes edge cases during seeks, restarts and heavy-load scenarios where the worker could leave buffers in inconsistent states. It prevents buffer corruption and deadlocks caused by premature timeouts.

5) Background / periodic loading moved into async workflow
- doBackgroundLoading() performs lightweight checks and requests loads (s.requestBufferLoad) and uses asyncLoader->signal() rather than doing heavy work on the audio thread.
- The audio callback calls doBackgroundLoading at a coarser interval controlled by BG_LOAD_CHECK_INTERVAL and guarded by lastLoadFrame/totalFramesProcessed to avoid doing per-callback scans every time.

Why: reduces hot-path work inside the realtime callback and moves disk/decoder work into the worker thread.

6) start/stop/seek ordering fixes
- start():
  - init_simd_dispatch() is run on AudioSystem construction.
  - mixerState is set to playing (1) BEFORE starting the device so the callback sees the correct state immediately.
  - A prediction anchor (lastQueriedFrames/lastQuerySystemTime/lastQueryPlaybackRate) is initialized at start to give smooth playback position predictions right away.
- stop():
  - mixerState is set to paused (2) BEFORE stopping the device to avoid the callback overriding engine state during ma_device_stop.
- seekToPCMFrame():
  - Pauses engine state early and pauses the asyncLoader; calls waitUntilIdle to ensure worker is not mid-write.
  - Stops the device if running, resets per-stream buffers (resetState + fillInitialBuffer + sync preloads), and repositions the workerDecoder directly from the main thread while worker is paused/idle (safe because workerDecoder is worker-owned but worker is guaranteed idle).
  - Re-initializes the prediction anchor on seek.

Why: prevents race conditions where the callback and main thread could simultaneously mutate state leading to corrupted buffers or unexpected restarts. Also addresses coarse seek issues with stb_vorbis worker decoder when the worker is left at frame 0 but buffers are reset to another position.

7) Prediction / playback position smoothing
- lastQueriedFrames, lastQuerySystemTime, lastQueryPlaybackRate — atomic anchors — are updated from the audio callback using the longest stream's filePosition (not totalFramesProcessed). This ensures predictions follow actual source consumption (and respect playbackRate changes).
- getPlaybackPosition now interpolates based on the anchor and system clock; base anchor is set on the first call if needed.

Why: fixes drift caused by previously anchoring to the wall-clock output counter which does not follow playbackRate or seeks properly.

8) Reduced atomic RMW churn in audio callback
- readFromBuffer accumulates frame progress locally in the hot loop and uses s.filePosition.fetch_add(toRead, ...) but the code caches a lot of flags to avoid repeated unnecessarily expensive atomic operations. There are also comments noting potential further optimization to accumulate and do a single store at the end.

9) BackgroundTrack, SoundEffectInstance, SoundEffectPool updates
- BackgroundTrack::readFrames uses g_mix_func.
- SoundEffectInstance has explicit move ctor and move assignment to correctly handle its std::atomic<bool> playing member.
- SoundEffectPool tracks playingCount and uses instance vectors; API for play/stop remains the same but benefits from the mixing/path updates.

10) AudioMixerManager triple-buffer snapshot fix
- publishSnapshot now computes the triple buffer indices robustly (handles r==n case and else case using next = 3 - r - n) to avoid index clashes and ensure snapshot swap correctness.
- Reader/newest index atomic usage is carefully ordered for lock-free snapshot publishing and reading from audio callback.

11) Misc fixes & safety
- destroy() resets totalFramesProcessed and lastLoadFrame to avoid underflow in comparisons after a restart.
- Many places use explicit memory_order for atomics to avoid races.
- MAX_CALLBACK_FRAMES checked to prevent buffer overwrite in pitched playback.

Performance, regressions & TODOs
-------------------------------
- The major performance wins are runtime AVX2 dispatch and moving heavy work out of the realtime callback into AsyncLoader.
- There remain comments (BOTTLENECK) pointing to:
  - initial synchronous multi-buffer fill on loadFiles which stalls startup for many streams — a potential improvement is to do initial prefetch on a worker and swap when ready.
  - SignalsmithStretch FFT cost in realtime callback when stretchEnabled — the code provides an option to disable stretch and use a cheap linear resampler.
  - Potential micro-optimizations to limit per-decode atomic increments and consolidate filePosition updates at larger granularity.

API Notes for callers / binding layer
-------------------------------------
- No changes to external API signatures are expected; internal behaviour changed to be more robust.
- If you rely on getPlaybackPosition, it now uses a smoothed prediction anchored from the audio callback that respects playbackRate and seeks.
- Mixer state semantics:
  - 1 = playing, 2 = paused, 3 = stopped/idle.
  - start()/stop()/seekToPCMFrame ordering changed to avoid races — bindings should not attempt to change mixerState directly.
- You can toggle stretch via AudioSystem::setStretchEnabled(bool). If you disable stretch, the engine will use cheap linear resampling (lower CPU cost, different quality).

Quick map: where to look in code
--------------------------------
- SIMD runtime dispatcher: init_simd_dispatch(), has_avx2_runtime(), mix_avx2(), g_mix_func definition.
- Decoder & triple buffer logic: struct DecoderStream (asyncState fields, trySwapBuffers).
- Async worker: class AsyncLoader (worker, tryLoadNextBuffer, tryLoadLoadingBuffer, waitUntilIdle).
- Audio callback, background loading and prediction anchors: AudioSystem::data_callback, doBackgroundLoading, lastQueriedFrames, lastQuerySystemTime.
- Seek/start/stop ordering & device handling: AudioSystem::start, stop, seekToPCMFrame.
- Background tracks & SFX: BackgroundTrack, SoundEffectInstance, SoundEffectPool read/playing logic.
- Snapshot triple-buffer: AudioMixerManager::publishSnapshot and audioCallback.