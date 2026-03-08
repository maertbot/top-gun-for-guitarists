# Top Gun for Guitarists — Build Brief

## Concept
A browser arcade flight game controlled by real guitar input. Pitch controls altitude, strum intensity controls thrust, and playing specific intervals/effects triggers weapons and defense. Keyboard fallback so anyone can play.

The experience: you're in a canyon run, your guitar IS the flight stick. Play louder to accelerate, hit a high note to pull up, smash a power chord to fire.

## Aesthetic
- Military tactical hardware meets vintage arcade — think F-117 targeting system crossed with a 1988 vector graphics cabinet
- Matte black background, white/cyan vector wireframes, red accent text, monospace typography
- CRT scanline overlay, subtle phosphor glow on active elements
- HUD elements that look like actual avionics: altitude bar, speed gauge, threat indicator, ammo count
- NOT cartoony — cool, serious, slightly absurd

## Core Gameplay
- Canyon Run: single-mission arcade slice. Player flies through a procedurally-generated canyon at increasing speed
- Enemies: surface-to-air missile turrets, enemy fighters, canyon walls
- Guitar controls:
  - Pitch (frequency detection) → altitude (high note = pull up, low note = dive)
  - Strum amplitude → throttle (loud = fast)
  - Specific intervals: perfect 5th = missile lock, octave = afterburner, power chord = cannon burst
  - Silence (< threshold) = coast
- Keyboard fallback: WASD/arrows for altitude/throttle, space=fire, shift=afterburner — fully playable without guitar
- Adaptive soundtrack: engine drone + synth score that reacts to player intensity
- Replay system: record session, export 30-second highlight clip (canvas recording or gif)

## Tech Stack
- Vanilla JS + HTML5 Canvas (no heavy frameworks — this needs to be fast)
- Web Audio API for guitar input + soundtrack
- Pitchy.js or manual autocorrelation for pitch detection (verify CDN exists before using)
- Deploy: GitHub Pages (push to gh-pages branch) OR a single self-contained index.html that opens locally
- No build step required — pure browser, zero dependencies except what loads from verified CDNs

## Build Phases with Test Gates

### Phase 1: Audio Input Engine
Build the guitar/mic input pipeline with pitch detection and amplitude analysis.
- Web Audio API: getUserMedia → analyser node → FFT
- Pitch detection: implement McLeod pitch method or use pitchy.js (verify CDN first)
- Classify: frequency → pitch class, amplitude → throttle level (0–1), detect power chord (energy across multiple harmonics)
- **TEST GATE**: Open test page, plug in guitar (or use mic). Play low note → reads <200Hz. Play high note → reads >500Hz. Strum hard → amplitude >0.7. Strum soft → amplitude <0.3. Play power chord → triggers "power chord detected" flag. All 5 checks pass = Phase 1 done.

### Phase 2: Flight Engine + Collision
Build the core arcade flight simulation.
- Procedural canyon: scrolling vector wireframe walls that narrow and get more complex over time
- Player ship: simple F-117-style polygon, physics: inertia on altitude changes, momentum on throttle
- Collision detection: player vs walls, vs projectiles
- Enemies: turrets (fire tracking missiles), fighters (simple patrol patterns)
- **TEST GATE**: Run headless sim (keyboard only, no audio). Fly for 60 seconds without crash → valid. Hit a wall → game over triggers. Enemy missile hits player → shield depletes. Score increments correctly. All 4 checks = Phase 2 done.

### Phase 3: Guitar → Flight Integration
Wire Phase 1 audio output into Phase 2 flight engine.
- Pitch maps to target altitude smoothly (lerp, not snap)
- Amplitude maps to throttle with dead zone below noise floor
- Power chord detected → cannon fires
- Perfect 5th interval detected → missile lock UI appears, hold 1 second → fires
- Silence threshold: below 0.05 amplitude = coast (no input)
- **TEST GATE**: Play guitar into mic. Pull up note → ship climbs. Dive note → ship dives. Loud strumming → ship accelerates. Power chord → cannon burst appears on screen. Silence → ship coasts. All 5 = Phase 3 done.

### Phase 4: Adaptive Soundtrack + HUD
- Synth engine: bass drone (reacts to throttle), lead synth (reacts to altitude), percussion (on combat events)
- HUD: avionics-style overlays — altitude bar, speed gauge, threat radar (enemies in range), ammo count, shield %, score
- CRT overlay: scanlines + slight phosphor bloom on canvas elements
- Keyboard control display: always visible in corner for non-guitar players
- **TEST GATE**: Play a full 60-second run. Soundtrack changes noticeably during combat vs. cruising. HUD updates in real time. CRT effect visible. Keyboard controls visible and functional. All 5 = Phase 4 done.

### Phase 5: Deploy + Replay Export
- Deploy: self-contained index.html OR push to GitHub Pages
- Replay: use MediaRecorder API to capture canvas + audio during run
- On game over: show score, offer "Download Replay" (webm) and "Share" (URL with seed)
- Seed-based procedural generation: same seed = same canyon layout
- **TEST GATE**: Open from cold URL (or file) in Chrome and Firefox. Start game. Complete a run. Game over screen appears with score. Click "Download Replay" → .webm downloads and plays back correctly. Share URL with seed → same canyon layout regenerates. All 5 = Phase 5 done.

## Morning Deliverable
Matt opens a URL (or index.html). He sees a matte-black tactical canyon briefing screen. He clicks "INITIATE CANYON RUN." He can either plug in his guitar/use his mic OR use keyboard. He flies. He dies. He shares the replay link with someone.

## Stretch Goals (only if phases 1-5 complete early)
- Leaderboard (localStorage, no server)
- "Jimi Mode": whammy bar simulation via pitch bend detection
- Second mission: "Maverick Intercept" — dogfight against three fighters

## After Building — Compound Engineering (NON-NEGOTIABLE)

Before committing, complete ALL of these:

### 1. Verify Dependencies
- For every CDN URL, npm package, or external dependency: run `curl -sI <url>` to confirm it returns 200, not 404.
- Do NOT trust version numbers from your training data. Verify they exist.

### 2. Extract Lessons Learned
Create or update `DEV-NOTES.md` in the project with:
- **What worked** — approaches, libraries, patterns that were effective
- **What broke** — things that failed, why, and how you fixed them
- **What was surprising** — unexpected behavior, gotchas, edge cases
- **How to extend** — clear instructions for adding features

### 3. Document Gotchas
In DEV-NOTES.md, add a "Gotchas" section:
- Version incompatibilities discovered
- Browser/platform quirks
- Configuration that's non-obvious
- Anything that took more than one attempt

### 4. Commit Message
Write a clear commit message describing WHAT changed and WHY.

### 5. Notify when done
When completely finished with all 5 phases passing their test gates, run:
openclaw system event --text "Done: Top Gun for Guitarists is built and deployed. All 5 phase tests passed." --mode now
