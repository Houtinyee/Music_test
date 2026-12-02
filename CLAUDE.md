# Fretline

Web app for practising guitar and bass by reading tabs while playing. Static site, no build step, no dependencies of our own; deployable on GitHub Pages (the mic needs https or localhost).

## Files
- `index.html`: all UI, canvas drawing (drawStage/drawFret/drawCard), transport and scheduler, mic pipeline (`enableMic`, `micPoll`), drills, Endless mode, settings (localStorage key `fretline.v1`), phone layout (`@media (pointer: coarse)`, focus view, Wake Lock).
- `core.js`: pure logic, UMD (`window.TabCore` in the browser, `require` in Node): ASCII/Guitar Pro parsing (alphaTab 1.3.1 from jsDelivr), technique tokenizer, YIN pitch (`yin`, `periodicityAt`), FFT/chroma/`judgeChord`, 122 chord shapes, `Grader`, harmony engine, `EndlessGen`, `applyTechnique`, `INSTRUMENTS`.
- Voice key finder: `TC.KeyFinder` in core.js (pitch-class histogram of held notes, fading memory, learned tuning offset, Krumhansl-Kessler profiles over `TC.KEYS`); UI is the Voice tab in index.html (`voiceFeed` is called from `micPoll` with its own YIN range 65-1100 Hz, `voiceDraw` holds a key for 1.5 s before switching once fairly sure).
- Streak effects: `TC.Streak` / `TC.streakTier` / `TC.STREAK_TIERS` in core.js (tiers at 5, 10, 20, 35, 50). In index.html `FX` (the stage) and `FXC` (the drill card) with `fxHit` / `fxMiss` / `fxReset`; `fxStep` moves particles, `fxBack` draws the colour, fire, counter and tier-up banner behind the tab, `fxFront` the sparks and rings on top; `fxFrame` sets `data-streak` and `--streak` for the CSS glow. A streak breaks on a note swept as missed (follow / Endless), a wrong note in wait mode, a skipped note, or the first mistake on a drill card; restart, a new song, a mode change and the song's end reset it quietly. Toggle `#fxOn` (saved as `fx`); `prefers-reduced-motion` drops the particles. The tab is clipped at x = 26 (under the string names) instead of being painted over, so the tint shows there.
- Delay test ("Measure delay", Practice tab): `TC.measureDelay` in core.js matches onsets to clicks within [-early, +late), first onset per click only, then takes the median refined to the mean of hits within max(40 ms, 3 × MAD). In index.html `CAL` with `calStart` / `calTick` / `calHeard` / `calFinish`: 4 count-in clicks then 12 to play on, 0.8 s apart; `calHeard` is called from micPoll's onset detector so the test measures the same lag grading sees. The result goes into Input delay (`#lat`, 0-500 ms, `S.latMs`), which shifts grading only. Count-in onsets all at one offset mean the click leaks into the mic (the message suggests headphones). Play, a drill or turning the mic off stops a running test.
- `test.js`: `node test.js`, 53 test groups. Run after every change to core.js.
- `README.md`: user-facing feature list; keep it in sync with features.

## Rules
- Keep core.js free of DOM and Web Audio so it stays testable in Node.
- Per-instrument constants (guitar vs bass) live in `TC.INSTRUMENTS` (minF, maxF, fft, pitchDelay, decide, rmsWin); don't hard-code instrument behaviour in index.html.
- Notes carry technique flags: legato ('h'|'p'|'slide'), slideTo, bend, release, dead, pm, vib, harm, ghost, slap ('T'|'P'). `TC.soundOf(note)` gives the sounding MIDI pitch.
- Edit the files in place. Don't commit to git unless asked.

## Mic detection (tuned Nov 2026)
- Gate = max(sensitivity floor slider, 2.5 × tracked room noise). No fixed gate.
- Onsets: loudness jump over the quietest of the last 3 readings, or a burst of high frequencies (re-pick on a ringing string).
- Pitch: YIN; when other strings ring, fall back to `periodicityAt` at the expected note's frequency, accepted only if it clearly beats the notes a step either side. Wrong notes must still be rejected.
- Chords: spectral chroma template match, thresholds in `CHORD_TUNE`; benchmark ~100% accepted / ~99.7% wrong rejected.
- Only validated with synthesized audio (Karplus-Strong plucks, bench scripts), never on a real instrument. Treat real-world reports as the ground truth.

## Testing in a browser
- Headless Chrome driven over CDP from Node scripts with synthesized audio fed through real AnalyserNodes; check screenshots visually.
- Run `pkill -f "remote-debugging-port"; sleep 1` before each script, and use a different debug port per script, or stale Chrome processes cause false failures.
- Pause the playhead (set `S.cursor`) when sampling canvas draws, or it drifts and tests flake.
- Phone targets: tap targets at least 36 px, inputs 16 px.

## Known limits
- Chord check is lenient for chords differing by one implied note (A vs A7, C vs Cadd9).
- ASCII tabs have no rhythm; timing comes from dash spacing.
- Guitar Pro repeats are not unrolled.
- The mic can't tell slap from fingered notes; T/P are for the player to follow.
- The delay test was validated only in headless Chrome with synthesized plucks (injected 150/250/450 ms came back as 180/280/475: a steady ~25-30 ms of the app's own detection lag on top, which is meant to be included). Its result also includes the player's habit of playing early or late.
- The scrolling tab is drawn at `ctx.currentTime`, not shifted by the output latency, so with Bluetooth headphones it runs ahead of the sound. Input delay only shifts grading.
