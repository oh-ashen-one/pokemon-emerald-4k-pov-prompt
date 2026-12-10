# GOAL — Pokémon Emerald POV (5 Hoenn towns), 4K, built 100% in code, rendered on Colab

You are running this build on your own, from start to finish. Make a **30-second first-person POV film**: one walk at eye height through the **5 most memorable towns of Pokémon Emerald**, 6 seconds each, each one imagined as a **photoreal real place** (as if the game's towns existed). Make it cinematic, and every town has to hit within its first second. Everything is built in Blender Python. No AI video and no downloaded models or textures.

Work folder: `<work-dir>/` (pick an empty folder on your machine). Everything you create lives there.

---

## 1. Reference repo (learn from it, don't copy it)

Clone `https://github.com/awesomeguy2323/magepunk-city-walk` into `<work-dir>/ref/` and read all of it before writing any code. It's the quality bar: a photoreal first-person city walk built only in bpy and rendered with Cycles + OptiX.

Study these and match the quality, with your own implementation:
- **The walk camera:** eye height 1.66 m, natural step bob and sway, handheld micro-drift, a believable walking speed of about 1.4 m/s.
- **The procedural materials:** stone, mortar, wood, plaster, roof tiles, grass, water, grime and wear, with no image textures.
- **Ray-marched clouds** and the sky and sun setup.
- **The post pass** (`post.py`): atmospheric haze, light shafts, bloom, AgX tone curve and film grain.
- **The audio** (`audio.py`): footsteps synthesized in sync with the camera's steps, and panned positional sounds, all driven by the same motion arrays as the camera.
- **The multi-GPU frame splitting.**

The repo has **no license**. Don't copy its files, assets or city layout. Write your own code in `<work-dir>/build.py` (one file, or a small package next to it).

Optional: if you've built an earlier Blender POV project of your own, read its notes (its prompt, next-steps and report files, and its `colab/` runner) and fix every problem they list before starting this one. Also fold in the lessons in section 7 below.

---

## 2. The shot (30 fps, 900 frames, 2160×3840 vertical 9:16)

One continuous POV walk at eye height 1.66 m with the magepunk-style handheld walk camera. **Each town gets 180 frames (6.0 s).** Each segment **opens already mid-walk** (step-bob phase already running, never a standing start) with **the town's most iconic angle in frame within the first second (30 frames)**. Hero landmarks must be big in frame, not tiny (see section 7).

Between towns there is a **short eased white flash/fade of 8–10 frames** (like a route transition in the game), centered on the segment boundary: white rises with smootherstep, peaks (fully white for 1–2 frames) at the boundary frame, then falls away onto the new town. The camera teleports to the next town's stage at the white peak only. **No hard whip pans, no hard cuts.** The flash is a pure function of the frame number, applied in the deterministic NumPy post pass (frames that are fully white can be written locally, without Colab).

Build the five towns as five separate stages in one scene (offset by 2 km or more in world space), so each frame loads and renders on its own.

| Time | Frames | Town and beat |
|---|---|---|
| 0.0–6.0 s | 1–180 | **1. Littleroot Town.** A quiet early morning in a tiny cozy village: a few small houses with **red and blue roofs**, the **Pokémon lab** (a larger white-walled building with a grey-blue roof and a small antenna), fenced gardens and flower beds, **tall grass at the edge of town**, soft trees, a parked **moving truck**, mailboxes, a dirt-and-gravel path with grass edges. Soft low morning sun, long gentle shadows, dew on the grass, light mist, a few small birds. Camera path: a steady forward walk down the path, a gentle drift of the gaze toward the lab, and a slow ease-in as the tall grass at the edge of town comes into frame. |
| 6.0–12.0 s | 181–360 | **2. Slateport City.** A sunny seaside market street: **striped canopy stalls** (red/white, blue/white), crates, fruit and fish, the **harbor** with moored boats, a **lighthouse** at the end of the pier, a big **cargo ship** with containers, gulls (Wingull-like silhouettes, distant) wheeling overhead, boardwalk planks and paving. Hard bright noon sun, deep blue sea, warm haze. Camera path: walk down the market street toward the harbor, then a **slow stop and look-around** (frames ~290–340: walk decelerates to a stand, the head slowly turns left toward the stalls then right toward the lighthouse and ship, then starts to walk again just before the flash). |
| 12.0–18.0 s | 361–540 | **3. Fortree City.** Giant trees with **treehouses** built into and around the trunks, linked by **rope-and-plank bridges** with rope handrails, rope nets and ladders, platforms, lanterns, leaves and moss everywhere. Warm green high-canopy light with light shafts through the leaves, drifting motes. Camera path: walk **along a plank bridge** with the ropes to either side, a slight bridge sway, creaking planks, glimpses of other treehouses and the forest floor far below. **Clearance checks against the rope handrails and every bridge mesh are mandatory** (≥ 0.4 m in every frame). |
| 18.0–24.0 s | 541–720 | **4. Lilycove City.** A coastal city built on a hill at **golden hour**: the big multi-storey **department store** building, the **art museum** with its distinctive roof and entrance, a beach and promenade, the **sea** and a harbor with boats, palm-like trees, warm low sun, long shadows, glowing windows. Camera path: walk up a cobbled hillside street, with a **smooth pan/tilt reveal** (eased, ≤ 60°/s) from the street across to the department store and the bay. |
| 24.0–30.0 s | 721–900 | **5. Sootopolis City.** Inside a huge **volcanic crater**: **white stone houses carved into the cliff walls**, terraces and stairways, domes and arches, and the **deep blue lake** filling the center, reflecting the sky. Camera path: descend a white stone stair/promenade along the lake, then from about frame 810 a **big, eased tilt-up reveal** of the sky through the **crater rim**, with a **faint, huge, green serpentine silhouette (Rayquaza-like)** gliding through the clouds high above, very distant, mostly haze and cloud-veiled. **Fade to black over the last ~12 frames (889–900)**; frame 900 is fully black. The audio has a wind tail past the fade. |

### Camera rules (hard)
- Lens 20–24 mm (vertical frame). Eye height 1.6–1.7 m (the bridge and stairs too).
- **Never let the camera go inside or touch any mesh.** Check this in code every frame: minimum distance from the camera to any geometry must be ≥ 0.4 m. Fail the build if any frame breaks it.
- **No whip pans.** Angular speed stays ≤ 60°/s except at the flash peak. All tilts and pans are eased (smootherstep). Each town's camera path is different (see the table).
- No visible body parts unless they're fully textured and look real. If hands or feet don't pass your own QC, leave them out.

### World rules
- **Grounded and photoreal, but true to each town's layout and colors in the game.** Recognizable landmarks are built in code, from procedural geometry and materials.
- Scale must feel right: doors are about 2.1 m, people-scale props are everywhere, the Fortree trees are very big, the Sootopolis crater walls are 100 m or more.
- Use enough variety that no two houses, stalls or trees read as copies (seeded randomization of heights, colors, layouts and weathering).
- Small Pokémon-like creatures (Wingull, Taillow, Zigzagoon, a Rayquaza-like silhouette) are **optional**. Keep them **distant or in silhouette**, and only if they pass your own look-test QC. **Never place a badly modeled creature close to the camera.**
- **No people close up, no text, no logos, no signage with readable letters.**

### Make every frame independent (needed to split frames across GPUs and resume)
- **No simulation caches.** Anything that moves (gulls, bridge sway, water, leaves, grass, clouds, the serpent) is a deterministic function of the frame number (animated procedural nodes, 4D noise in the shader, or precomputed arcs from a fixed seed).
- Any frame must render correctly when run on its own via `--frame-list`.

---

## 3. Render settings (4K native, no upscaling)
- Resolution 2160×3840, 30 fps, 900 frames.
- Cycles with GPU (OptiX on NVIDIA, otherwise CUDA). Adaptive sampling, noise threshold around 0.02, max samples 64. OIDN denoise. Motion blur on (shutter about 0.5). AgX tone mapping with a medium-high contrast look.
- Volume step rate tuned for speed. If volumes dominate render time, raise the step size before dropping samples.
- Apply the post pass (haze, light shafts, bloom, grain, flash/fade) yourself, in the compositor or in a NumPy step. It must be deterministic per frame.

---

## 4. Colab: use whatever GPU you get first

Use a `colab` CLI (any command-line tool that can start, poll and stop Colab runtimes) with an isolated config at `<work-dir>/colab/state.json`. Write a small runner in `<work-dir>/colab/` (`worker.py`, `poll.py`, `colab_safe.py`, `progress.json`, `budget.json`), or adapt one from an earlier project if you have it. Give this project's Colab sessions their own name prefix (for example `pov-`), and make `colab_safe.py` refuse any session name without that prefix, so it never touches sessions that belong to other jobs.

- **GPU type doesn't matter.** Request a GPU runtime and accept the first one Colab gives you (G4, L4, A100, T4 or anything else). Don't retry for a specific type. If the account allows a second concurrent GPU session, start one and split frames across both. If it refuses (the limit is about 2), carry on with one.
- **All rendering happens on Colab.** Never render frames on your local GPU. The local machine only writes code, runs the build check on the CPU, polls, validates, composites and encodes.
- Install the Blender Linux build on the VM that matches the version you develop against locally (check `blender --version` first). Render headless.
- Before rendering, check `nvidia-smi` on each VM. If another process is using the GPU, kill the session and request a new one. This GPU is for our job only.
- Chunks are 24 frames. Workers run `--resume` and write a tar plus a `.done` marker per chunk. The poller downloads, validates and rebalances missing frames to a live VM, and re-creates dead sessions with an `-rN` suffix. **The source of truth is `<work-dir>/out_frames/` on your local machine.** A frame only counts if it's at least 10 KB and decodes.
- Keep the poller alive. Run it under tmux (give it its own session name), with a watchdog that restarts it if its pid dies. Once the render is going, arm your own 5-minute wake-up timer and re-arm it until DONE.md exists.
- Anything that needs PIL (for example writing black or white PNGs) runs locally, not on Colab Blender, which has no PIL.

### Budget (hard)
- `budget.json`: own spend cap **85 Colab units**, balance floor **150 units**. Log the starting balance.
- After the bench (section 5), project the cost: `frames × sec_per_frame / 3600 × units_per_hr × 1.12`. A comparable 15 s, 450-frame film used only about 14 units, so 900 frames of this one should land well under the cap, but the bench decides. If the projection is over the cap, cut cost in this order: volume step size, then the noise threshold, then max samples (never below 32). **Never drop below 4K.** If it's still over the cap, stop and write the reason in `STATUS.md`.
- Stop the moment spend reaches the cap or the balance hits the floor.

---

## 5. Phases (in order, each one verified before moving on)

1. **Plan.** Write `PLAN.md` and `SHOTLIST.md` (the frame-by-frame camera path for all 5 towns, the beats, the transitions and the asset list).
2. **Build check (local CPU).** `build.py --mode test` builds the scene headless with no errors, prints object and material counts per town, and runs the camera-clearance and angular-speed checks across all 900 frames.
3. **Look test (Colab).** Render these 10 key frames at 1080×1920 at full quality: 30 and 150 (Littleroot), 210 and 330 (Slateport), 390 and 510 (Fortree), 570 and 690 (Lilycove), 750 and 880 (Sootopolis), plus transition frames 176–185 as a cheap strip. Composite them to `test/`. Critique them hard against the reference repo's frames. Is the ground photoreal and not tiled? Does the town's iconic landmark read, and is it big enough in frame? Does each town match the game's layout and colors? Is the light right? Iterate at most 3 rounds, and write each round's critique to `REPORT.md`.
4. **Bench.** Render 5 frames at full 4K settings, one per town's heaviest beat (for example 120, 300, 450, 640, 850). Record seconds per frame and units per hour, and project the cost for 900 frames from the per-town average.
5. **Full render.** All 900 frames at 4K on Colab, as in section 4.
6. **Post + audio.** Run the post pass (including the flash/fade) on every frame. Synthesize the audio in NumPy from the same motion arrays as the camera:
   - Footsteps in sync with the steps, per surface: **grass** (Littleroot), **boardwalk** (Slateport), **wooden planks with creaks** (Fortree), **cobbles** (Lilycove), **white stone** (Sootopolis).
   - Per-town ambience: birds and a light breeze (Littleroot); sea, gulls, market murmur and a ship horn far away (Slateport); wind in leaves, creaking ropes and bridges (Fortree); waves and a town murmur (Lilycove); a deep lake, wind echo inside the crater and a low airy swell on the reveal (Sootopolis).
   - A soft whoosh on every transition, ambiences cross-fading through it.
   - A wind tail after the fade to black. No music, no narration.
   - Master to −14 LUFS integrated and −1 dBTP. Master the WAV to about −1.5 dBTP so the AAC encode stays at or below −1.0 dBTP, and measure the final MP4, not just the WAV.
7. **Encode.**
   - `out_final/pokemon_emerald_pov_4k.mp4`: 2160×3840, 30 fps, H.264 High at level 5.2 (or HEVC if H.264 can't hold quality), about 45–60 Mbps, AAC 48 kHz, `+faststart`.
   - `out_final/pokemon_emerald_pov_iphone.mp4`: the same 4K, H.264 High at level 5.1, about 35 Mbps, mp42 brand.
   - `out_final/pokemon_emerald_pov_preview.mp4`: 1080×1920, **under 45 MB**.
   - `out_final/spot/`: full-resolution PNG stills, **at least 1 per town** (use the strongest frame of each).
8. **Verify.** Use `ffprobe` to confirm the size, fps, **900 frames and 30.0 s**, that the audio stream is there, and the loudness (on the MP4). No black frames except the last fade, no frozen or duplicate frames, and every frame in `out_frames/` validates.

---

## 6. Reporting and stop conditions
- Keep `STATUS.md` current. After every phase and every 30 minutes during the render, write the phase, frames done out of 900, units spent, the balance, live sessions and any errors, with timestamps.
- **Verify, then announce.** Never write "rendering" or "done" until frames actually exist on disk and pass validation. If Colab refuses a GPU or a session dies with 0 frames, say so in `STATUS.md` straight away, with the time, and keep retrying every 5 minutes for up to 60 minutes before stopping.
- When it's finished, write `DONE.md` with the output paths, the render stats (seconds per frame, total GPU hours, units spent) and an honest list of what still looks weak.
- Stop and write the reason in `STATUS.md` if: the budget cap or balance floor is hit; the build fails the same check 3 times in a row; Colab gives no GPU for 60 minutes; or anything would need a paid service other than Colab units.
- Never print or log secrets, tokens or account names.
- Don't post anything anywhere.

---

## 7. Lessons from an earlier run of this pipeline (an Attack on Titan POV; fix these up front, don't rediscover them)
1. **Cobblestones read as a repeating pebble grid.** Don't tile one pebble pattern. Build ground as individual stones/pavers/planks with per-piece random size, rotation, height, color and gaps, break the tiling with world-position macro noise (wear patches, dirt, moss, puddles, edge crumble), and displace the surface. The same goes for grass, planks, sand and white stone. Look at the ground at 1:1 crop in the look test.
2. **The hero was too small.** In the earlier film the giant hero character came out too small in frame. Here, **each town's hero landmark** (Littleroot lab, Slateport lighthouse/harbor, a Fortree treehouse cluster, the Lilycove department store, the Sootopolis lake and crater rim) must fill **at least about 30% of the frame height** at its beat, and be visible in the first second. Check the framing on the look-test frames, and enlarge or move the landmark rather than leaving it small.
3. **Light.** The earlier first look test had the street in deep shadow, a flat grey sky and unlit facades. Pick the sun elevation and azimuth per town on purpose (early soft morning, hard noon, canopy shafts, golden hour, crater light), check nothing important sits in a big shadow, and set exposure from the first test.
4. **Volumes read as opaque blobs.** Keep haze, mist and cloud densities low (start around 0.03–0.06), use multi-octave noise, and test them against a bright sky.
5. **Hollow, not solid.** Window frames, arches and door frames are built as perimeter bars so the glass and recess show. No solid boxes standing in for openings.
6. **Clipping.** Check every big prop (ships, trees, buildings, the serpent) for intersecting geometry and nothing floating, before the first render.
7. **Silhouettes.** Gulls and birds need swept wings, not flat crosses.
8. **Arches and domes** use real wedge/radial voussoirs or a smooth shell, not stepped rectangles.
9. **Audio.** Watch the true peak after the AAC encode (it added about +0.25 dB last time).
10. **Colab.** Sessions get preempted. Re-create dead ones as `-rN` right away and keep the poller and watchdog alive. Don't request non-raytraced frames (pure white or black frames) from Colab.
11. **Look-test discipline.** Critique honestly. If a town reads as a toy, fix it before the full render.
