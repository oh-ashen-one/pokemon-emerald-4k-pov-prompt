# pokémon emerald 4k pov prompt

the exact prompt we gave gemini neon to build a 30s native-4k vertical (2160×3840, 30 fps) first-person pov walk through the 5 most memorable towns of pokémon emerald, 6 seconds each: littleroot town, slateport city, fortree city, lilycove city and sootopolis city, each one imagined as a photoreal real place. it's built 100% in blender python (cycles), with no ai video and no downloaded models or textures, and every frame is rendered on google colab gpus.

![slateport city, frame from the final 4k film](assets/preview.jpg)

![the five towns: littleroot, slateport, fortree, lilycove, sootopolis](assets/towns.jpg)

this is not ai video. every frame is a real blender render from code the agent writes.

## quick start

1. make an empty folder (`<work-dir>`) and put `PROMPT.md` in it.
2. open an agentic coding cli like gemini (the gemini cli / agy) and paste the contents of `PROMPT.md` in as a `/goal`, so it runs on its own from start to finish. don't add extra instructions.
3. it plans, builds the five towns in blender python, runs look tests and a bench on colab, then renders all 900 frames at 4k, adds the post pass and the synthesized audio, and encodes the final mp4s.

you'll need blender installed locally, a google colab account with gpu access (the prompt caps spend at 85 colab units with a 150-unit balance floor), python with numpy, and ffmpeg.

## what's in the prompt

- **the shot:** one continuous walk at eye height, 180 frames per town, with a short eased white flash between towns like a route transition in the game, and a fade to black at the end.
- **the five towns:** littleroot (cozy houses, the lab, tall grass), slateport (seaside market, harbor, lighthouse), fortree (treehouses and rope bridges), lilycove (hillside coast at golden hour, department store, museum) and sootopolis (white stone houses in a crater around a deep lake, ending on an upward reveal through the crater rim).
- **camera rules:** 20–24 mm lens, eye height 1.6–1.7 m, never inside or touching a mesh (checked every frame), no whip pans, a different camera path per town.
- **world rules:** grounded and photoreal but true to each town's layout and colors, landmarks built in code, creatures only distant or in silhouette, no people close up, no text or logos.
- **frame independence:** no simulation caches, so frames can be split across gpus and resumed.
- **render settings:** native 4k cycles on gpu, 64 max samples, oidn, motion blur, agx.
- **colab runner:** take the first gpu colab gives you, 24-frame chunks, a poller with resume and rebalancing, and the budget logic.
- **audio:** numpy-synthesized from the camera motion: footsteps per surface, per-town ambience, transition whooshes and a wind tail. no music, no narration.
- **phases:** plan, build check, look test, bench, full render, post + audio, encode, verify.
- **reporting and stop conditions,** plus a list of lessons from an earlier run (tiled-looking ground, hero landmarks too small, and more).

## reference

the prompt points the agent at [awesomeguy2323/magepunk-city-walk](https://github.com/awesomeguy2323/magepunk-city-walk) as the quality bar for the walk camera, procedural materials, ray-marched clouds, post pass, audio and multi-gpu frame splitting. that repo has **no license**, so the prompt says to learn from it, not copy its files, assets or city layout. none of its code is in this repo.

private machine paths and setup details from our run were swapped for generic placeholders like `<work-dir>`. the creative and technical spec is otherwise unchanged.

## what's in this repo

- `PROMPT.md` — the prompt
- `assets/preview.jpg` — a frame from the final film
- `assets/towns.jpg` — one frame from each of the five towns

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your film.
