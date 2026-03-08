# Top Gun for Guitarists — Build Brief v2

## Concept
A 90-second browser arcade dogfight controlled by improvising on guitar. A rhythm track plays (drums + bass). You jam over it. Your playing style drives how your F-14 Tomcat flies and fights. Low and slow = stalking. Fast and loud = aggressive. Bend a note = barrel roll. The game reads your energy, not specific notes. Every run sounds different because every jam is different.

Keyboard fallback so anyone can play without a guitar.

## The F-14 Tomcat
The player's jet MUST be an F-14 Tomcat — the iconic Top Gun jet. Key visual features:
- Variable-sweep wings (wings swept back at high speed, spread forward at low speed — animate this based on player speed)
- Twin vertical stabilizers (the distinctive twin-tail silhouette)
- The overall silhouette should be immediately recognizable as an F-14, rendered in vector wireframe style
- Reference: the plan view silhouette with swept wings, twin engines, twin tails
- At high speed/throttle: wings sweep back. At low speed/cruise: wings spread forward. This is a real F-14 feature and should be animated.

## Aesthetic
- Military tactical hardware meets vintage vector arcade — F-117 targeting system crossed with 1988 Battlezone
- Matte black background, white/cyan vector wireframes, red accent text, monospace typography
- CRT scanline overlay, subtle phosphor glow on active elements
- HUD that looks like actual avionics: altitude bar, speed gauge, threat indicator, shield %, score
- The F-14 rendered as a clean vector wireframe polygon from a top-down or slight 3/4 perspective
- NOT cartoony — cool, serious, slightly absurd

## Core Design: Dogfight Jam
This is an improvisational game. Dogfights are like a jam band solo. There is a backing rhythm track (drums + bass), but how you solo over it affects how you fly. The game doesn't judge your notes — it reads your STYLE.

### Guitar → Flight Mapping (style-based)

| What you play | What happens |
|---|---|
| Low register | Dive / aggressive attack angle |
| High register | Climb / evasive |
| Loud | Fast, forward, reckless (wings sweep back) |
| Quiet | Precise, careful, stealth (wings spread) |
| Lots of notes (shredding) | Rapid maneuvers + spray fire |
| Sustained note | Steady lock-on (hold to charge shot) |
| Bend | Barrel roll (dodge incoming, ~1s invincibility) |
| Silence / rest | Coast, reload, breathe |
| Playing on the beat | Flow state — tighter handling, score multiplier, visual contrails |

Detection requirements (all style-based, no specific pitch/interval detection needed):
- Pitch register: which third of the player's calibrated range (low/mid/high)
- Amplitude: RMS level normalized to player's calibrated max
- Note density: notes per second (onset detection)
- Bend detection: continuous pitch rise >1 semitone without a new onset
- Beat alignment: onset timing vs. BPM grid

### Keyboard Fallback Controls
- W/Up = climb, S/Down = dive
- A/Left, D/Right = strafe/dodge
- Space = fire
- Shift = afterburner (speed boost)
- Q = barrel roll
- Fully playable, fun on its own

## Calibration Screen (before first run, ~15 seconds)
1. "Play your lowest comfortable note" → sets pitch floor
2. "Play your highest comfortable note" → sets pitch ceiling
3. "Strum hard" → sets amplitude ceiling
4. "Bend a note" → calibrates bend threshold

This means ANY guitar, ANY tuning works. Beginner with 5-fret range or shredder with full neck — both get a playable game.

## Screen Design for Guitarists
The player is holding a guitar. They glance at the screen, not stare. Design for peripheral vision:
- Jet stays center-screen, world scrolls toward player (endless-runner style, not free flight)
- 80% of screen = the game world. Top strip = altitude/speed/shield (big, simple). Bottom strip = live oscilloscope waveform of guitar input (looks like avionics AND shows detection is working)
- The ENTIRE SCREEN pulses subtly with the beat — border glow or background intensity throb. Player internalizes rhythm visually without a metronome widget.
- Threats = red flashes from direction of incoming. Obvious, no need to read details.
- Generous hitboxes and forgiving physics. Guitar latency exists. Don't punish it.
- Barrel roll invincibility window is generous (~1 second)

## Audio Feedback > Visual Feedback
The player's ears are already engaged. Use them:
- Barrel roll → satisfying whoosh + swell in backing track
- Lock-on → rising tone
- Hit landed → crunch/explosion
- Getting hit → shield impact sound
- Flow state → backing track swells, gets richer
- Near miss → dramatic flyby sound

## Reactive Backing Track (Programmatic)
Generate drums + bass via Web Audio API from BPM + key + player intensity:
- Default: ~100 BPM, key of Am (displayed on screen so player knows)
- When player shreds: drums intensify (add fills, open hi-hat → ride), bass gets busier
- When player is quiet: strips to hi-hat tick and bass pulse
- When player is in flow (on-beat): everything locks in, groove tightens
- This makes it feel like a real jam — the band follows YOU
- BPM and key shown on briefing screen. Could offer 2-3 presets: Blues (Am, 95bpm), Rock (E, 120bpm), Funk (Dm, 105bpm)

## 90-Second Structure (Waves)
1. **Intro (10s)** — open sky, groove starts, feel out the controls. No threats.
2. **Wave 1 (20s)** — 2-3 fighters, learn combat feel
3. **Wave 2 (25s)** — more enemies, turrets, backing intensifies
4. **Wave 3 (25s)** — ace pilot. Adapts to your style: shredders get a speed demon, slow players get a tactical sniper.
5. **Outro (10s)** — victory lap or flaming wreckage. Score card.

## Humor
- **Callsign selection** before mission: Whammy, Capo, Feedback, Shred, Flatpick, Tremolo
- **Briefing screen**: dead serious, absurd. "Intelligence reports the enemy has deployed a Bb diminished seventh. Approach with extreme caution." / "Your mission: establish air superiority in the key of A minor."
- **Wingman radio chatter** during gameplay (text popups, brief): "Bogey at 3 o'clock — try a pentatonic approach vector!" / "You're flat, Maverick. Literally." / "Nice bend. That bogey didn't see it coming."
- **Game over**: "Your guitar was recovered from the wreckage. It was still in tune."
- **Score card** rates musicality: "Style: Pentatonic Berserker. Rhythm: Tight. Barrel Rolls: 4. Notes that technically weren't in key: many. Rating: Kenny Loggins Would Be Proud."

## Build Phases with Test Gates

### Phase 1: Audio Input Engine + Calibration
Build guitar/mic input pipeline with all style-based detections.
- Web Audio API: getUserMedia → analyser node
- Pitch detection: autocorrelation method (no external library — implement McLeod or similar)
- Detect: pitch register (low/mid/high of calibrated range), amplitude (RMS), note density (onset count/sec), bend (continuous pitch rise >1 semitone without new onset)
- Build calibration screen (4 steps as described above)
- Build beat alignment detector (compare onset times to BPM grid)
- **TEST GATE**: Open test page. Play guitar/mic. Verify: low note registers as "low", high as "high", loud strum shows high amplitude, quiet shows low, rapid playing shows high note density, bending a note triggers bend detection, calibration flow completes and adjusts ranges. All 7 checks pass = Phase 1 done.

### Phase 2: Flight Engine + F-14 + Canyon
Build the core arcade flight game with keyboard controls first.
- F-14 Tomcat vector wireframe: recognizable silhouette with variable-sweep wings that animate based on speed
- Scrolling canyon/sky: vector wireframe terrain, stars, horizon
- Physics: altitude (smooth lerp), speed (momentum), position
- Enemies: fighters (simple patrol + chase), turrets (fire tracking missiles), ace pilot (wave 3 — adapts to player style)
- Collision: generous hitboxes, shield system (3 hits)
- 90-second wave structure with difficulty progression
- Keyboard controls fully working
- **TEST GATE**: Play full 90-second run with keyboard only. F-14 is clearly recognizable as an F-14 (twin tail, swept wings). Wings animate with speed. Enemies appear in waves. Ace pilot in wave 3. Getting hit depletes shield. Score works. All 6 checks = Phase 2 done.

### Phase 3: Guitar → Flight Integration
Wire Phase 1 audio detections into Phase 2 flight engine.
- Pitch register → altitude target (smooth lerp, not snap)
- Amplitude → throttle (with dead zone below noise floor) → wing sweep animation
- Note density → maneuver speed + fire rate
- Sustained note → lock-on charge
- Bend → barrel roll (~1s invincibility, satisfying animation)
- Beat alignment → flow state (tighter handling, score multiplier, contrail visual)
- Silence → coast
- **TEST GATE**: Play guitar into mic while game runs. Low notes → jet dives. High notes → jet climbs. Loud → jet speeds up, wings sweep back. Bend → barrel roll animation + invincibility. Sustained note → lock-on indicator appears. Playing on beat → contrails appear. All 7 = Phase 3 done.

### Phase 4: Reactive Backing Track + Audio Feedback + HUD
- Programmatic backing track: drum pattern + bass line generated via Web Audio API oscillators/samples
- Reactive to player intensity: shredding → drums fill, quiet → stripped groove
- Key/BPM presets: at least Am/100bpm default, display on screen
- Audio feedback: barrel roll whoosh, lock-on tone, hit crunch, near-miss flyby, shield impact
- HUD: altitude bar, speed, shield, score (top). Oscilloscope waveform of guitar input (bottom). Beat pulse on screen border.
- CRT scanline + phosphor glow overlay on the whole canvas
- **TEST GATE**: Play a full run with guitar + backing track. Backing track plays and reacts to player intensity (louder when shredding, quieter when resting). Audio feedback sounds play on barrel roll, hit, lock-on. HUD updates in real time. CRT effect visible. Beat pulse visible. All 6 = Phase 4 done.

### Phase 5: Humor + Polish + Deploy
- Briefing screen with callsign selection, absurd mission description, humor text
- Radio chatter popups during gameplay (3-4 different quips)
- Game over screen with humor + musicality score card
- Title screen with "INITIATE CANYON RUN" button, guitar/keyboard mode selection
- Full flow: title → calibration (if guitar) → briefing → gameplay → score
- Mobile-responsive (playable on phone with keyboard fallback, guitar input works on mobile browsers with mic permission)
- Deploy as self-contained index.html (single file, no build step) hosted on GitHub Pages
- **TEST GATE**: Open from cold URL in Chrome. Full flow works: title → calibration → briefing → game → score. Humor text appears (briefing, radio chatter, game over). Score card shows musicality rating. Page works at mobile width. Deployed URL loads. All 6 = Phase 5 done.

## Morning Deliverable
Matt opens a URL. He sees a matte-black tactical briefing screen. He selects callsign "Whammy." The briefing reads: "Your mission: establish air superiority in the key of A minor." He clicks INITIATE. Calibrates his guitar in 15 seconds. The groove kicks in. He jams. An F-14 Tomcat with sweeping wings screams through a vector canyon. He bends a note — barrel roll. He shreds — spray fire. He gets shot down. "Your guitar was recovered from the wreckage. It was still in tune." Score: "Style: Blues Predator. Rating: Kenny Loggins Would Be Proud."

## After Building — Compound Engineering (NON-NEGOTIABLE)

### 1. Verify Dependencies
For every CDN URL or external resource: run `curl -sI <url>` to confirm 200, not 404. Do NOT trust version numbers from training data.

### 2. DEV-NOTES.md
Create DEV-NOTES.md with: what worked, what broke, what was surprising, gotchas, how to extend.

### 3. Commit Message
Clear commit message: WHAT changed and WHY.

### 4. Notify
When completely finished with all 5 phases passing their test gates, run:
openclaw system event --text "Done: Top Gun for Guitarists — F-14 Tomcat dogfight jam game built and deployed. All 5 phase tests passed." --mode now
