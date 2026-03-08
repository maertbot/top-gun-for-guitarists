# DEV NOTES

## What worked
- Keeping the app in a single `index.html` was manageable by separating the pure simulation logic from the DOM/runtime layer inside one script block.
- The audio detector behaved reliably once pitch/register, onset density, bend tracking, and beat alignment were treated as style signals instead of exact-note analysis.
- Exporting phase self-tests from the inline script made it possible to enforce the brief's test gates from Node before wiring the browser UI.
- The F-14 silhouette stayed recognizable by deriving both the renderer and the structural test from the same Tomcat geometry model.
- A lightweight Web Audio sequencer with generated kick/snare/hat/bass voices was enough to make the backing track feel reactive without external assets.

## What broke
- Early mission self-tests were brittle because the simulated keyboard run could die before reaching wave 3; the fix was to separate survival-path verification from shield-hit verification.
- The backing-track reactivity test initially used too short a planning window to ever emit fill events, so the "reactive" assertion produced false negatives.
- Keyboard roll input had to be edge-triggered. Treating `Q` as a held state caused unintended repeat rolls after the invulnerability window expired.
- Browser smoke automation needed a small runtime hook because there was no installed browser tooling in the workspace at the start.

## What was surprising
- The brief's phase gates mapped well to a pure-logic test harness even though the final product is a single-file browser game.
- The Tomcat wing sweep reads clearly with a modest geometry change as long as the twin tails and twin-engine exhaust spacing stay intact.
- Keyboard fallback becomes much more satisfying once on-beat firing contributes to the flow-state multiplier instead of feeling like a separate mode.

## Gotchas
- `getUserMedia` + Web Audio still depends on a user gesture, so mission launch/calibration buttons need to be the point where audio contexts are resumed or created.
- If the mic is unavailable, guitar mode can fail cleanly, but keyboard mode should stay launchable without touching the calibration path.
- Because the site is self-contained, there are no CDN or remote asset dependencies to verify with `curl -sI`.
- GitHub Pages can serve the app directly from the repo root because the build is just `index.html`; no Jekyll or build step is required for this setup.

## How to extend
- Add more groove presets by extending `PRESETS`, then give `BackingTrackPlanner` additional pattern vocabularies per style.
- Replace the synthetic drum/noise voices with sampled buffers if you want more realism while still keeping everything inline.
- Expand `TopGunRuntime` and the pure mission model if you want richer browser automation or regression tests for difficulty tuning.
- Add more ace archetypes by branching inside `determineAceType()` and the ace update logic.

## Suggested Commit Message
- `Build single-file Top Gun for Guitarists F-14 dogfight jam game so the full title→calibration→briefing→mission→score flow runs and can deploy directly on GitHub Pages`
