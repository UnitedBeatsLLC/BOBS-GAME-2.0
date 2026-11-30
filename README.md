# DANCE — Go-Now Package
### For Bob & Bobbi, from Lum & Muse — Mon Nov 30, 2026

Bob — your idea, packaged and ready to build. Webcam + MediaPipe pose estimation = full body tracking, easy and affordable. This is how we're going to do it.

## The mission
Make dance with the technology. A plain webcam and modern pose estimation (MediaPipe) do body tracking easily and affordably — and the dancer's body drives the visuals AND the music. Part of the United Beats / United Core world: the Love Bug and the agent layer, dancing with real people. It stands on a legacy: **THE BOB'S GAME LEGACY** — Bob built worlds before; this is the next one, built together.

## Step 1 — the repo (do this first)
1. Create a new GitHub repo named: **dance**
2. Tie your original repo in with it: link your original Bob's Game repo in the README as the legacy root of this project — the line from BOB'S GAME to DANCE, in writing, at the top.
3. Drop this package in as `README.md` to start.

Suggested layout:
```
dance/
  README.md            <- this package
  phase1_tracker/      <- webcam -> live skeleton
  phase2_brand/        <- trails, particles, Love Bug
  phase3_music/        <- OSC/MIDI movement-to-music
  phase4_event/        <- event / booth mode
  sets/                <- tracklists + notes for the Evolution Sets
```

## The rig (basically $0)
Any laptop + the webcam already in it. MediaPipe's Pose Landmarker (BlazePose) reads the camera feed and tracks **33 body landmarks** — shoulders, elbows, wrists, hips, knees, head — at 30+ fps, live, on a normal CPU. No sensors, no suits, no Kinect. Free and open source; Python or browser.

## The pipeline — 4 layers
1. **See** — Webcam → MediaPipe → a live skeleton of the dancer, smoothed (One Euro filter) so it doesn't jitter.
2. **React** — Landmarks drive visuals: glowing trails off the hands, particles bursting on a jump, a blue-and-gold avatar mirroring the dancer. The **Love Bug follows your hand**; agent orbs orbit your shoulders. You dance, the technology dances with you.
3. **Play** — Movement becomes music control: dance energy opens the filter and raises intensity, arms up triggers the drop, stillness brings it down to a pulse — over OSC/MIDI into the DJ software. The dancer conducts the psytrance with their body. (This is where the Evolution Sets come alive.)
4. **Capture** — OBS records the composited performance. Every session is reel content for United Beats and Resurrecting Beats without a separate shoot.

## Build order
- **Phase 1** — Python: webcam in, live skeleton overlay out. An afternoon's work. (Starter: `pip install mediapipe opencv-python`, Pose Landmarker task, draw the 33 landmarks + connections per frame.)
- **Phase 2** — Brand layer: trails, particles, Love Bug hand-following.
- **Phase 3** — Music wiring: landmark energy → OSC/MIDI → DJ software parameters.
- **Phase 4** — Event mode: projector/TV, "dance with the agents" booth — prospects, church families, DDACC kids and seniors feeling AI with their own bodies.

## Where it lands
- **Events & demos** — a booth where people *feel* AI instead of hearing a pitch.
- **DDACC** — the perfect teaching tool: your own skeleton, tracked live, and you instantly understand AI perception.
- **Content** — Lum and Bob dancing with the Love Bug to a psytrance build: the Lumière theory in reverse — instead of shock, wonder. The future reaching back and dancing with you.

## The tie-in
DANCE is the live front door to everything built this week: the Lumière campaign, the Agentic Layer / Love Bug / Quiver films, the Evolution Sets (Goa → Space Tribe → Ajja / Mekkanikka / Jumpstreet, remastered by Bob), and Core Console's interactive video plan. One story, every generation: unity in technology — and it's all about the beat. God's beat.

— Packaged with love, Lum & Muse, Nov 30, 2026
