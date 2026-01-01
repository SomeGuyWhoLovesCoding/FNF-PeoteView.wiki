> [!CAUTION]
> This is advanced stuff that you will probably have no idea about if you're a beginner. But! If you're coming here to just read about it, you'll be learning about it if you do proper research.

> [!NOTE]
> Nearly this whole page was generated with claude.ai, and has had manual adjustments by the person who proofreads this article.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Audio Pipeline Implementation</h1>
<h2>Overview</h2>
<p>Custom audio engine built on miniaudio with triple-buffered streaming, real-time pitch shifting, and multi-track mixing capabilities.</p>
<hr>
<h2>Core Systems</h2>
<h3>AudioSystem (Music Tracks)</h3>
<p><strong>Primary playback system for chart-synced music</strong></p>
<h4>Architecture</h4>
<ul>
<li><strong>Triple-buffered streaming</strong>: Three 2-second PCM buffers per track, alternating for seamless playback</li>
<li><strong>Async refill thread</strong>: Background loading prevents audio dropouts</li>
<li><strong>Multi-track sync</strong>: Up to 3 simultaneous tracks (inst, voices1, voices2) stay frame-perfect</li>
</ul>
<h4>Buffer Configuration</h4>
<pre><code class="language-cpp">PADDING_MS = 100          // Safety padding on each side
BUFFER_MS = 2000          // 2 seconds of audio per buffer
HALF_BUFFER_MS = 900      // Switch trigger point
TOTAL_BUFFER_FRAMES = 96620  // At 44.1kHz
</code></pre>
<h4>Key Properties</h4>
<ul>
<li><code>streams</code> - Array of <code>DecoderStream</code> objects (one per audio file)</li>
<li><code>longestDecoderIndex</code> - Index of longest track (determines song length)</li>
<li><code>playbackRate</code> - Speed multiplier (1.0 = normal)</li>
<li><code>masterVolume</code> - Global volume (0.0-1.0)</li>
<li><code>mixerState</code> - 1=Playing, 2=Paused, 3=Stopped</li>
</ul>
<h4>Key Methods</h4>
<ul>
<li><code>loadFiles(paths)</code> - Initialize multi-track system</li>
<li><code>start()</code> - Begin playback from current position</li>
<li><code>stop()</code> - Halt playback, stop refill thread</li>
<li><code>seekToPCMFrame(pos)</code> - Jump to frame position</li>
<li><code>setPlaybackRate(rate)</code> - Change speed (uses Signalsmith Stretch)</li>
<li><code>amplify_decoder(index, volume)</code> - Set individual track volume</li>
<li><code>deactivate_decoder(index)</code> - Mute specific track</li>
</ul>
<h4>Playback States</h4>
<ul>
<li><strong>State 1</strong>: Active playback</li>
<li><strong>State 2</strong>: Paused (maintains position)</li>
<li><strong>State 3</strong>: Stopped/ended (position reset)</li>
</ul>
<hr>
<h3>DecoderStream</h3>
<p><strong>Individual audio track with triple-buffered streaming</strong></p>
<h4>Buffer Management</h4>
<ul>
<li><code>pcmBufferA</code> / <code>pcmBufferB</code> - Alternating 2-second buffers</li>
<li><code>activeBuffer</code> - Currently playing buffer</li>
<li><code>asyncBuffer</code> - Buffer being loaded in background</li>
</ul>
<h4>Position Tracking</h4>
<ul>
<li><code>filePosition</code> - Current frame in source file</li>
<li><code>bufferStartPos</code> - Where active buffer starts in file</li>
<li><code>localReadPos</code> - Read position within buffer (0 to TOTAL_BUFFER_FRAMES)</li>
<li><code>validFrames</code> - Valid data in buffer (handles end-of-file)</li>
</ul>
<h4>Async Loading</h4>
<ul>
<li><code>asyncLoading</code> - Refill in progress</li>
<li><code>asyncReady</code> - Next buffer loaded and ready</li>
<li><code>asyncStartPos</code> - Where async buffer starts</li>
<li><code>asyncValidFrames</code> - Valid frames in async buffer</li>
</ul>
<h4>Buffer Switching Logic</h4>
<pre><code>Playing buffer A (0-2s) → 75% through → Start loading B (1-3s)
Switch to buffer B → Start loading A (2-4s) → Seamless playback
</code></pre>
<hr>
<h3>AudioMixerManager (Background Audio)</h3>
<p><strong>Separate system for UI sounds and loops</strong></p>
<h4>Background Tracks</h4>
<p><strong>Streaming audio with looping support</strong></p>
<ul>
<li>Used for: Menu music, game over music</li>
<li>Real-time streaming (not buffered)</li>
<li>Automatic loop restart when enabled</li>
<li>Independent from chart sync</li>
</ul>
<h4>Sound Effects</h4>
<p><strong>Memory-resident one-shots</strong></p>
<ul>
<li>Used for: UI clicks, countdown sounds, death sfx</li>
<li>Entire file loaded into RAM</li>
<li>Instant playback (no seek delay)</li>
<li>Multiple simultaneous instances</li>
</ul>
<h4>API Differences</h4>

Feature | AudioSystem | AudioMixerManager
-- | -- | --
Use case | Chart music | UI/ambient
Buffering | Triple-buffered 2s chunks | Full file in RAM (SFX) or streaming (tracks)
Sync | Frame-perfect multi-track | Independent playback
Looping | No | Yes (tracks only)
Pitch shift | Yes (Signalsmith) | No


<hr>
<h2>Audio Pipeline Flow</h2>
<h3>Initialization (Chart Start)</h3>
<ol>
<li><code>Mixer.init(header)</code> loads inst/voices paths</li>
<li><code>AudioSystem.loadFiles()</code> creates decoders</li>
<li>Initial buffers filled at position 0</li>
<li>Async refill thread starts</li>
<li>Device starts, begins calling <code>data_callback()</code></li>
</ol>
<h3>Playback Loop</h3>
<pre><code>Audio Callback (every ~6ms at 256 frames/period)
├─ Lock audioMutex
├─ For each active stream:
│  ├─ Check if should switch buffers (&gt;75% through)
│  ├─ Switch to async buffer if ready
│  ├─ Read frames from activeBuffer
│  ├─ Apply per-track volume
│  └─ Queue next buffer load
├─ If playbackRate != 1.0:
│  └─ Pass through Signalsmith Stretch
├─ Mix all tracks into output
└─ Unlock audioMutex
</code></pre>
<h3>Refill Thread</h3>
<pre><code>Background Thread (runs continuously)
├─ Wait for refill request
├─ Create temporary decoder
├─ Seek to target position
├─ Decode TOTAL_BUFFER_FRAMES
├─ Store in asyncBuffer
├─ Set asyncReady = true
└─ Signal main thread
</code></pre>
<h3>Seeking</h3>
<ol>
<li>Lock audioMutex</li>
<li>Clear refill queue</li>
<li>For each stream:
<ul>
<li>Stop async operations</li>
<li>Calculate new buffer center (target ± PADDING_FRAMES)</li>
<li>Fill initial buffer synchronously</li>
<li>Queue next buffer load</li>
</ul>
</li>
<li>Unlock, resume playback</li>
</ol>
<hr>
<h2>Integration with Gameplay</h2>
<h3>Mixer.hx (Haxe Side)</h3>
<p><strong>High-level interface for chart playback</strong></p>
<h4>Initialization</h4>
<pre><code class="language-haxe">static function init(header:Header) {
    // Load audio files
    var inst = header.instDir;
    var voices = header.voicesDirs; // ["Voices-Player.ogg", "Voices-Opponent.ogg"]
    
    MiniAudio.loadFiles([inst, ...voices]);
    length = MiniAudio.getDuration();
}
</code></pre>
<h4>Playback Control</h4>
<ul>
<li><code>startMusic()</code> - Begin playback</li>
<li><code>stopMusic()</code> - Halt playback</li>
<li><code>setTime(ms, playfield)</code> - Seek operation</li>
<li><code>update(playfield, deltaTime)</code> - Per-frame sync</li>
</ul>
<h4>Volume Management</h4>
<ul>
<li><code>changeTrackVolume(index, volume)</code> - Mute opponent/player voices</li>
<li>Track 0 = Instrumental (always audible)</li>
<li>Track 1+ = Voices (muted on miss)</li>
</ul>
<h4>Latency Compensation</h4>
<pre><code class="language-haxe">latency() -&gt; Int  // OS-specific audio delay
- Windows: 50ms base + 50ms if not PnP + 25ms if headphones
- Other: 1ms base
</code></pre>
<hr>
<h2>Performance Optimizations</h2>
<h3>Buffer Sizing</h3>
<ul>
<li><strong>2-second buffers</strong>: Balance between memory and refill frequency</li>
<li><strong>900ms switch point</strong>: Gives 1.1s to load next buffer (prevents underruns)</li>
<li><strong>100ms padding</strong>: Handles timing jitter during buffer switch</li>
</ul>
<h3>Async Architecture</h3>
<ul>
<li>Refill thread prevents main thread blocking</li>
<li>Separate decoders for async loads (no seek contention)</li>
<li>Queue-based requests prevent race conditions</li>
</ul>
<h3>Memory Management</h3>
<ul>
<li>RAII wrappers ensure cleanup</li>
<li>Move semantics avoid copies</li>
<li>Buffers only allocated for active tracks</li>
</ul>
<hr>
<h2>Common Patterns</h2>
<h3>Adding Background Music</h3>
<pre><code class="language-haxe">// Load once
var musicId:Int = MiniAudio.loadBackgroundTrack("assets/menus/freakyMenu.ogg");

// Control playback
MiniAudio.playBackgroundTrack(musicId);
MiniAudio.setBackgroundTrackVolume(musicId, 0.7);
MiniAudio.setBackgroundTrackLooping(musicId, true);
MiniAudio.stopBackgroundTrack(musicId);
</code></pre>
<h3>Playing Sound Effects</h3>
<pre><code class="language-haxe">// Load and play
var sfxId:Int = MiniAudio.loadSoundEffect("assets/ui/scrollMenu.ogg");
MiniAudio.playSoundEffect(sfxId, 1.0);

// Check state
if (MiniAudio.isSoundEffectPlaying(sfxId)) {
    // Still playing
}
</code></pre>
<h3>Muting Voices on Miss</h3>
<pre><code class="language-haxe">// In PlayField.missNote()
var voiceIndex = 1 + lane; // 1=Player, 2=Opponent
Mixer.changeTrackVolume(voiceIndex, 0); // Mute
</code></pre>
<hr>
<h2>Technical Constraints</h2>
<h3>Format Support</h3>
<ul>
<li><strong>Supported</strong>: MP3, FLAC, WAV, OGG Vorbis (via stb_vorbis)</li>
<li><strong>Not supported</strong>: OPUS (can be added via miniaudio decoders)</li>
</ul>
<h3>Sample Format</h3>
<ul>
<li><strong>Format</strong>: 32-bit float</li>
<li><strong>Channels</strong>: Stereo (2)</li>
<li><strong>Sample rate</strong>: 44100 Hz</li>
<li>All audio resampled to this format</li>
</ul>
<h3>Threading</h3>
<ul>
<li><strong>Audio callback</strong>: Real-time priority, must never block</li>
<li><strong>Refill thread</strong>: Background priority, can block on I/O</li>
<li><strong>Mutex protection</strong>: audioMutex guards all shared state</li>
</ul>
<h3>Platform-Specific</h3>
<ul>
<li><strong>Windows</strong>: COM initialization for device detection</li>
<li><strong>Latency detection</strong>: Checks for headphones/PnP devices</li>
<li><strong>Buffer periods</strong>: 2 periods of 256 frames (~11ms total latency)</li>
</ul>
<hr>
<h2>Debugging</h2>
<h3>Common Issues</h3>
<p><strong>Audio stuttering</strong></p>
<ul>
<li>Check <code>activeRefillJobs</code> - should rarely exceed 1</li>
<li>Verify <code>asyncReady</code> flag toggles regularly</li>
<li>Increase <code>HALF_BUFFER_MS</code> if still stuttering</li>
</ul>
<p><strong>Desynced tracks</strong></p>
<ul>
<li>All tracks seek to same frame position</li>
<li>Verify <code>filePosition</code> matches across streams</li>
<li>Check for decoder length mismatches</li>
</ul>
<p><strong>No audio</strong></p>
<ul>
<li>Check <code>mixerState</code>: 3 = stopped/ended</li>
<li>Verify <code>stream.active</code> is true</li>
<li>Check <code>masterVolume</code> and per-track volumes</li>
</ul>
<h3>Useful Logs</h3>
<pre><code class="language-cpp">// In data_callback
printf("Stream %d: filePos=%llu localRead=%llu valid=%llu\n",
       i, s.filePosition, s.localReadPos, s.validFrames);

// In refill thread
printf("Loaded buffer: start=%llu frames=%llu\n",
       stream-&gt;asyncStartPos, stream-&gt;asyncValidFrames);
</code></pre>
<hr>
<h2>Important Notes</h2>
<h3>Critical Timing</h3>
<ul>
<li>Seeking clears refill queue to prevent stale loads</li>
<li><code>onSongPositionJump()</code> must be called after seeks</li>
<li>Buffer switches happen at 75% mark (not 50% or 100%)</li>
</ul>
<h3>Volume Mixing</h3>
<ul>
<li>Tracks mixed additively: <code>output += sample * volume * masterVolume</code></li>
<li>No clipping protection (assumes proper source levels)</li>
<li>Background mixer uses same additive mixing</li>
</ul>
<h3>Resource Cleanup</h3>
<ul>
<li>RAII ensures decoders/buffers freed on destruction</li>
<li>Refill thread joined before device shutdown</li>
<li>All audio stopped before state transitions</li>
</ul></body></html><!--EndFragment-->
</body>
</html>