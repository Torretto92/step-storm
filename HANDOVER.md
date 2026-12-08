# Step Storm — handover

Last updated: 9 December 2026

## Where things live
- **Play:** https://torretto92.github.io/step-storm/ (GitHub Pages, branch `main`, root)
- **Repo:** github.com/Torretto92/step-storm
- **Local copy:** `Step Storm` folder on Dominic's desktop (`OneDrive\Desktop\Step Storm`)
- **Everything is one file:** `index.html` (no build step, no libraries; Google Fonts only)
- `songs/` + `songs/songs.json` — drop-in folder for extra MP3s (e.g. Suno songs); currently empty `[]`

## What's built
- DDR-style 4-lane arrow game. Arrows rise bottom → top.
- **Controls:** PC uses arrow keys or D F J K, Enter, Esc, Tab (options), L (load your own music), mouse clicks/wheel. Phone uses tap lanes (multi-touch, holds), swipe the song wheel, tap menus, pause button top-right.
- **25 songs**, all synthesised in code (no audio files):
  - 13 originals: trance, eurobeat, happy hardcore, drum & bass, chiptune; 136–200 BPM; Overdrive Omega is the boss.
  - 12 classical piano pieces (public domain, arranged from memory): Ode to Joy, Für Elise, Canon in D, The Entertainer, Hall of the Mountain King, Rondo alla Turca, Jingle Bells, Minuet in G, Can-Can, Morning Mood, Toccata in D Minor, Flight of the Bumblebee.
- **Load your own music (L):** beat detection (FFT onsets + tempo autocorrelation) writes charts automatically.
- **Charts:** generated per difficulty: EASY, NORMAL, HARD, EXPERT, CHALLENGE (levels 1–20). Holds, jumps, 16ths from Hard up.
- **Scoring:** Flawless/Perfect/Great/Good/Miss, combo, life bar, grades AAA–E, best scores saved in the browser (localStorage).
- **Looks:** themed stages per song (city, sunset, sakura, concert, cave, space, arcade, snow), lit floor, spotlights, lasers, 3D tilted track, camera moves on choruses, bass-reactive stage, bloom glow (auto-off if the device is slow), dancers Neo/Rose/Bolt with moves that scale with combo, fever mode at 100 combo (gold arrows), text pops, themed hit particles, animated covers, 3D song wheel with spinning record, wipes, stage intro card, results podium with confetti, animated title with music.
- **Options:** scroll speed, audio offset, calibrate timing, no fail, volume, arrow skin (5), dancer, colour theme (4), 3D track, glow, camera moves, screen shake.

## How the code is laid out (inside `index.html` `<script>`)
1. **Setup:** canvas, `MOBILE`/`touchUI` flags, `settings` (localStorage), `best`.
2. **SONGS + `compose()` / `renderSong()`:** synth song data and pure-JS sample synthesis (kick, clap, hats, bass, stabs, pads, arp, supersaw/chip lead, sidechain, delay).
3. **`PIECES` + `composePiano()` / `renderPiano()`:** piano arrangements in a mini notation (`'E5 D#5 A4/2 r C4+E4/4'`, 1 step = 16th; `+` = chord; `r` = rest). Each piece is segments of `{rh:[bars], lh:[bars], tr, sc}`; rh/lh bar lengths must match, or `composePiano` throws.
4. **`DIFFS` + `buildChart()`:** density, grids, minGap, jump rate, holds, life drain per difficulty.
5. **Audio engine:** AudioContext, analyser, smoothed clock (`ctxNow` uses `getOutputTimestamp`), previews, iOS unlock (`navigator.audioSession='playback'` + a silent looping `<audio>`).
6. **`analyzeFile()`:** upload beat detection.
7. **Game state/judging:** `startGame`, `hit`, `judgeNote`, `updateGame` (hype beats → flashes/lasers/camera punch), `finish`.
8. **Input:** keyboard handler; touch/mouse module (`BTNS` tap registry rebuilt every frame, `laneAt`, wheel drag).
9. **Drawing:** sprite caches (`noteSpr`, `recSpr`, `textSpr`, `jacketSpr`), stages, dancer, screens (`drawTitle`, `drawSelect`/`drawSelectNarrow`, `drawOptions`, `drawCalib`, `drawGame`, `drawResults`), `bloom()`, `loop()`.
10. **Song builder:** background Web Worker (built from `renderSong`/`renderPiano` source), on-demand queue `requestBuild`; memory cap 10 songs on PC, 4 on phones.

## Adding things
- **New synth song:** add to `SONGS` (`style`: trance | eurobeat | hardcore | dnb | chip) and map a stage in `STAGE_OF`.
- **New piano piece:** add a function to `PIECES`, an entry in `PIANO_SONGS`, and a stage in `STAGE_OF`.
- **Suno/MP3 songs:** put files in `songs/`, list them in `songs/songs.json` as `{ "file": "name.mp3", "title": "...", "artist": "..." }`. They show in the list and are analysed on first play.

## Testing notes
Tested with headless Chromium + an autoplay bot (desktop, phone portrait and landscape): full combos, no console errors, ~60 fps.

## Open items
- **Phone sound fix (silent switch / iOS unlock):** pushed, but Dominic hasn't confirmed it works on his phone yet.
- **Suno songs:** none added yet.
- **Classical arrangements:** written from memory. Later parts of Can-Can, Toccata, Flight of the Bumblebee, Rondo alla Turca and The Entertainer are loose arrangements.
- **Ideas not built yet:** mods (mirror/hidden/sudden/boost), course/marathon mode, practice mode, XP and unlocks, daily challenge, stats page, 2-player, online leaderboard, step editor, battle mode vs CPU, dance mat/gamepad support, webcam dancing, story mode, workout mode, replays/ghost, live crowd, mashups, achievements, shareable score cards.
