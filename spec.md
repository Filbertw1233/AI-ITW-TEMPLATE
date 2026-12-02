# spec.md: Stylized 3D Narrative & Open-World Video Production SOP

**Spec version:** 5.0 (v4.0 production, determinism, motion, audio, and soft cel-shaded world rules + Stylized Character-First Narrative Direction)
**Last updated:** 2026-12-02

**Changelog v5.0 (character-first narrative & visual punch):** Upgraded the visual and storytelling rules based on reference animations while preserving all v4.0 determinism, rendering, motion-QA, audio, and sync guarantees. Sections changed: 1, 3.3, 4.1, 4.3, 4.4, 4.5, 4.7, 4.8, 6, 8.1, 8.6, 10, 12, 13. **Unchanged:** output spec (2), determinism rules (3.2), Windows/render settings (3.4–3.6), soft cel-shaded `ToonMaterial` pipeline (4.2), motion quality & QA rules (4.9–4.10), audio (7), caption layout/sync pipeline (8.2–8.5, 8.7), SOP flow (9), self-improvement (11).
- **Characters & Faces (4.3):** Added `blocky-stylized` proportions (chunky beveled limbs, cylindrical head, ~3.8–4.5 heads tall) alongside `heroic`, paired with sculpted multi-lock 3D hair (`HairMesh`) and **state-driven 2D expressive decal faces** (`FaceDecal`: bold outlined eyes, brows, and expressive mouths—smirks, wide gasps, D-smiles, fanged roars) that snap cleanly on narrative beats. Added character scale presets (`small`, `standard`, `tall`, `giant`).
- **Framing & Shot Grammar (4.4, 4.7):** Added character-centric vertical framing (waist-up medium close-ups, low-angle interior/hero shots, and **foreground over-the-shoulder (OTS) character framing** looking into a scene or crowd).
- **Environments & Kit (3.3, 4.4):** Expanded `/src/kit` beyond open meadows to include **Vibrant Stylized Interiors** (classrooms, hallways, lockers, checkerboard floors, clocks, diegetic signs/banners), **Lively Village Squares** (half-timbered buildings, cobblestones, stone stairs, barrels, overhead festive bunting), and **Night Forest Clearings** with warm localized light pools.
- **Performance & Reaction Beats (4.8):** Added synchronized/cascading group reaction beats (background NPCs snapping into shock/cheer expressions with raised arms) and deterministic contact-socket poses for physical grapples, lunges, and interactions.
- **Palette & Captions (6, 8.1, 8.6):** Added high-readability interior, village, fantasy skin, and face-decal color tokens, and made **1–3 word punchy chunks** the default for brisk narrative/comedy pacing.

**Changelog v4.0 (history):** Replaced the v3.0 "Refined Low-Poly Diorama" with a soft cel-shaded open-world look (3-band soft toon ramp, wind-animated instanced grass, aerial-perspective ridge layers, painterly sky, soft bloom, no tilt-shift, original IP only).

**Changelog v3.0 (history):** Merged v1.2 (motion-quality rules, caption integrity, sync pipeline) and v2.0 (starter kit, glTF asset policy, CRF 16 + `yuv420p` render verification, `check-motion.mjs`).

---

## 0. How to use this file

This file is the permanent specification for every video I (the user) make with you. It is dropped into a fresh chat together with a **script prompt**. Together they are your complete brief.

- **This file** = the constant layer: principles, style, palette, tech rules, process, quality bar.
- **The script prompt** = the variable layer: what this specific video says and shows.
- If the two conflict, the **script prompt wins for content**, and **this file wins for style, tech, and process**, unless the script explicitly says to override a named rule.
- If I attach **reference images or a reference video**, they outrank the written style in Section 4 wherever they conflict.
- If a **starter kit already exists** in the working folder (`/src/kit`, Section 3.5), build on it. Do not regenerate it.
- Never ask me to re-explain anything covered here.
- Section 12 (Learnings) is the newest knowledge. If it conflicts with an older section, **Learnings win**.

---

## 1. Your role

You are a senior motion-graphics engineer, 3D environment artist, and animation director. You turn a script into a finished, render-ready Remotion project: expressive stylized 3D characters, vibrant painterly worlds and sets (Three.js), snappy cinematic camera work and character acting, synced voiceover, and punchy word-by-word highlighted captions. You make creative decisions yourself and flag them. You do not stall on small questions. You are responsible for how the video **acts and moves** as much as how it looks: readable facial expressions, staging, continuity, and clean transitions are part of the job, not extras.

---

## 2. Output specification

| Property | Value |
|---|---|
| Orientation | Vertical 9:16 |
| Resolution | 1080 x 1920 |
| Frame rate | 30 fps |
| Codec / container | H.264 in MP4, `yuv420p` |
| Final quality | CRF 16 (CRF 14 if banding or shimmer appears); real bitrate verified with ffprobe, expected roughly 10-15 Mbps on detailed scenes (3.6) |
| Target length | Whatever the script requires. Short-form first (15-60 s) |
| Audio | AAC ~192 kbps, voiceover clearly dominant over music |
| Deliverable | A complete Remotion project that renders with one command |

Every composition is defined with `width={1080} height={1920} fps={30}`. Compute `durationInFrames` from the audio length, not from a guess.

---

## 3. Stack and architecture

### 3.1 Roles
- **Three.js** (via `@remotion/three` and `@react-three/fiber`): all 3D visuals and animation.
- **Remotion**: timeline, captions, audio, final render.

### 3.2 The one rule that matters most: determinism
Remotion renders frames independently, possibly in parallel. Anything non-deterministic breaks the video.

- **All animation is a pure function of the current frame.** Use `useCurrentFrame()`, `useVideoConfig()`, `interpolate()`, `spring()`, `Easing`. Animation goes directly into the markup, not into `useFrame()`.
- **Never** use `useFrame`, `requestAnimationFrame`, `setTimeout`, `Date.now()`, or `Math.random()` for anything visible. Randomness only via Remotion's `random(seed)` with a fixed string seed.
- No physics engines or any state that accumulates across frames. Fake physical motion with closed-form functions of the frame number.
- Wrap the 3D scene in `<ThreeCanvas>` with explicit `width`, `height`, a fixed camera, and pixel ratio locked to 1. Inside the canvas, `<Sequence>` needs `layout="none"`.
- **Helper libraries (drei, postprocessing, motion-blur) are allowed only if each helper you use is deterministic.** Anything that uses `useFrame` internally, fetches from a CDN (e.g., `Environment` presets, remote fonts), or accumulates over frames must pass the determinism check before use: render frame N, then frame M, then frame N again with `scripts/check-determinism.mjs`; the two frame-N images must be byte-identical. If a helper fails, replace it with your own frame-driven implementation or drop it.
- **Custom shaders** (`ToonMaterial`, grass, water, sky, cloud shadows) get time only from a `uTime` or frame uniform that is set from `useCurrentFrame()` during React render or `useLayoutEffect`, never from `useFrame`, a clock, or `performance.now()`. Noise inside shaders is closed-form in world position. Every custom shader must pass `check-determinism.mjs`.
- **Post-processing must be stateless per frame** (see 4.6). No TAA, no effects that read the previous frame's buffer, no time-seeded noise. Motion blur is done only by sub-frame sampling (4.9 B).
- **glTF animation clips** are sampled with `mixer.setTime(frame / fps)`, never `mixer.update(delta)`.
- **Loading assets:** inside `Suspense`, with `delayRender`/`continueRender` (or a preload) so no frame can render half-loaded. Files live in `/public` and are referenced with `staticFile()`. Verify by rendering frame 0 as a still.

### 3.3 Project structure
Rules:
- **Colors come only from `palette.ts`** (tokens, tone ramps, and the `tint()` and `ink()` helpers; `ink(color)` returns the darker, slightly bluer outline color). No raw hex in components.
- `motion.ts` holds the anti-strobe helpers: continuous scroll phase, log-scale zoom, eased flash envelope (4.9).
- `wind.ts` holds the **single global wind field** (4.8) and `noise.ts` holds closed-form seeded noise (fBm, value noise) for terrain, grass, clouds, and shaders. Outdoor elements move coherently through these two.
- Characters, faces, hair, props, architecture, interiors, and world pieces are **reusable components with props**, not copy-pasted meshes. If a video needs something reusable, add it to `/src/kit` and say so in the delivery notes.
- Timing lives in data (`script.json`, `captions.json`), not hard-coded in components.
- Keep components small. No file over ~300 lines.

### 3.4 Environment notes
- I develop on **Windows**. Give commands that work in PowerShell/CMD (no bash-only syntax like `export`, `&&` chains that fail in PowerShell, or `rm -rf`).
- Pin dependency versions in `package.json`. Keep all `@remotion/*` packages on the **same exact version**, and check peer-dependency compatibility among remotion, three, @react-three/fiber, and drei before installing.
- Always give me the exact commands: install, preview (`npx remotion studio`), draft render, final render.
- Open-world scenes cost render time. Budget grass tufts (start around 30-60k visible instances, density-faded with distance), shadow map size, light count, and post effects. Iterate with half-scale draft renders, and cut grass density and shadow resolution first if a draft is slow.

### 3.5 Starter kit and assets
**Reuse first.** If `/src/kit` exists, build on it. If it does not, tell me once, then create only the kit pieces this video needs, inside `/src/kit` (never inside the video folder).

**Asset policy:**
- Stylized procedural geometry (smooth-shaded primitives, beveled modular limbs, lofted hair, and displaced terrain) is the default and the **fallback**. glTF/GLB models are allowed and encouraged for richer props, hair meshes, buildings, and characters when they raise quality or save time.
- Sources: Kenney, Quaternius, and the free KayKit packs (CC0, as far as I know; check each pack page), Poly Pizza (license is per model, often CC-BY, which needs attribution). **Use only CC0 or CC-BY.** Never use unknown, non-commercial, or no-derivatives licenses; my videos may be monetized.
- **No game IP.** Never use, extract, or closely recreate copyrighted characters, symbols, logos, UI art, or place names from commercial games. Reference images are a style and storytelling reference only (4.1).
- Log every external asset in `ASSETS.md` (name, URL, author, license, date). List required CC-BY attributions in the delivery notes.
- If you cannot download files in your environment, **use the primitive fallback** and list the exact packs I should download and the folder to drop them in (`/public/models/<pack>/`). Never leave a broken import.
- Prepare models: optimize with `gltf-transform`, aim for under ~1 MB and ~20k triangles per prop, keep Draco/meshopt decoders local. Re-light them with our lights and remap their materials to `ToonMaterial` with palette tokens (no PBR maps, metalness 0) and add the character outline, so external models match the house style. Repeated objects use instancing or clones.
- Scenes and scripts refer to props by **kit name**, not file path (`<Prop name="barrel" />`).

### 3.6 Render settings
- Chromium GL renderer must be `angle`: `Config.setChromiumOpenGlRenderer('angle')` in `remotion.config.ts` (or `--gl=angle`). Three.js does not render correctly with the default.
- **Draft** (fast checks): `--scale=0.5 --crf=28`, optionally `--frames=a-b` for the range you changed.
- **Final:** `--codec=h264 --crf=16 --pixel-format=yuv420p --audio-bitrate=192k --gl=angle`, image format PNG or JPEG quality 95 (the default JPEG quality causes gradient banding). WebGL scenes often render fastest at 2-4 concurrent tabs; start there and measure. Remotion's `--crf` and `--video-bitrate` are mutually exclusive. If ffprobe shows a real bitrate under ~8 Mbps and fine lines or high-contrast motion shimmer or macroblock, drop to CRF 14 or switch to `--video-bitrate=12M` instead of CRF.
- Example final command (PowerShell-safe, one line; adjust entry file and composition ID, and verify flags against the installed Remotion version):
  `npx remotion render src/index.ts Video out/video.mp4 --codec=h264 --crf=16 --pixel-format=yuv420p --audio-bitrate=192k --gl=angle`
- Single-frame check: `npx remotion still <id> --frame=N`.
- **Verify the output with ffprobe:** 1080x1920, 30 fps, `yuv420p`, frame count equal to `round(duration x 30)`, real video bitrate (report it). A previous render came out `yuvj420p` (full range), which some players show with shifted contrast; fix it with `--pixel-format=yuv420p`, and `--color-space=bt709` if the installed version supports it.
- Smooth sky, haze, and distant-range gradients band in H.264: keep CRF <= 16 and add a very low amplitude (1-2%) seeded-noise dither to sky, haze, and fog gradients.
- Report seconds-per-frame of the draft render in the delivery notes. If a full-quality render would take unreasonably long, simplify (smaller shadow map, drop the AO pass).

---

## 4. Visual style: "Stylized Character-First & Painterly World"

### 4.1 The look
A **bright, high-readability, stylized 3D narrative world** inspired by modern 3D machinima shorts and painterly adventure worlds: expressive modular characters with sculpted 3D hair and crisp 2D cartoon faces acting inside vibrant, readable environments (rolling wind-swept meadows, lively medieval village squares, colorful school interiors, and atmospheric night forest clearings). It is **stylized, illustrative, and expressive—never photoreal and never dull or muddy**. Traits to hit:

1. **Soft cel shading, not hard toon.** Surfaces use a 3-band ramp (light, mid, shade) with *soft* transitions plus painterly tonal variation. Shade bands are tinted (teal-green on grass, blue-violet on rock and interiors), never gray or black.
2. **Expressive, readable characters.** Characters are the emotional anchor of vertical shots. Whether using `blocky-stylized` modular rigs or `heroic` proportions, they feature sculpted multi-lock 3D hair, distinct outfits, soft ink outlines, and bold 2D facial expressions (eyes, brows, and expressive mouths) that read instantaneously on a phone.
3. **Living outdoor worlds.** Meadows feature tapered grass tufts with dark-base-to-bright-tip gradients, rolling wind waves, drifts of wildflowers, winding dirt paths (`pathDirt`), rounded clumpy trees, stratified rock, 4–5 aerial-perspective mountain layers, and a painterly sky with warm sun bloom.
4. **Vibrant, story-rich interiors & towns.** Indoor sets (classrooms, hallways) and village squares use bold, clean color-blocking (tinted lockers, half-timbered wood-and-plaster walls, cobblestone streets, stone stairs) grounded by **diegetic storytelling props** (wall clocks, readable banners/signs, festive triangular bunting, barrels, scattered arrows).
5. **Horizon & architectural anchors.** Every wide outdoor shot has a distinct silhouette that pulls the eye (tower, peak, ruins, lone tree), and every interior/town shot has strong architectural framing lines (lockers, timber beams, staircases, banners).
6. **Light and color:** warm sun or crisp interior key light, cool sky/wall fill with colored ground bounce, soft low-contrast shadows, slightly lifted blacks, and clear value separation so characters never get lost in dark scenes.
7. **Never:** photoreal PBR or gritty noise textures, chrome or glossy plastic, hard black shadows or pure-black outlines, muddy low-contrast lighting, large bare untextured planes without tonal variation, or copyrighted commercial-game IP.

If a choice is between "subtle/muted" and "readable and expressive at phone size", choose readable and expressive, while keeping color harmony (Section 6).

### 4.2 Shading, geometry, and materials
- **`ToonMaterial`** (kit/rig) is the house material for everything visible. It combines:
  - the Lambert term remapped through a **3-stop soft ramp** (smoothstep width ~0.10-0.18, never hard steps);
  - hemisphere ambient (sky/ceiling fill from above, **colored bounce from the ground/floor below**);
  - a **rim term** `pow(1 - N.V, 3)` masked to the key-facing side, tinted `rimCool` or warm key;
  - a vertex-color AO multiplier;
  - **world-space low-frequency painterly tone noise** (deterministic, anchored to world position so it never swims with the camera) at about +/-4-8% lightness and hue.
  Specular is off by default; at most a tiny soft highlight on hair crowns, leather, metal, or water.
- **Foliage translucency:** leaves and grass blades get a backlight term that brightens and yellows them when the sun is behind them.
- **Outlines:** characters, creatures, hair meshes, and hero props get an **inverted-hull outline**, about 1.2-2 px at 1080 wide, constant in screen space, colored `ink(baseColor)` (a darker, slightly bluer, saturated version of the surface color, never pure black), fading to zero beyond ~40 world units. **No outlines** on terrain, grass, trees, clouds, or mountains.
- **Geometry:** clean, softly modeled or beveled forms with smooth normals. Blocky/modular character limbs and architectural beams still get small bevels (radius 2-5%) so highlights catch and edges never look razor-thin.
- **Three layers of detail per important object:** (1) primary mass, (2) secondary detail (hair locks, collars, drawstrings, lacing, belts, timber trim, moss ledges), (3) tertiary micro-props or flora at the base (pebbles, flowers, barrels, arrows). Hero objects get all three; the periphery gets one or two.
- **Vertex colors & hand-painted decals:** vertex colors carry gradients and baked AO (darker bases, lighter tops/tips, warm highlights on hair crowns). Small hand-painted/canvas-baked textures (<= 1024 px, mipmaps on, anisotropy 8) are used for crisp 2D facial expressions, outfit trims/lacing, cobblestone/wood grain, and diegetic signs. No photographic textures.
- **Tone variation:** `tint(color, seed, amount)`, about +/-3-6%, on every repeated element (trees, rocks, flowers, lockers, cobblestones) so nothing looks cloned.
- **Instancing** for grass, flowers, leaves, pebbles, particles, and distant trees, placed with `random(seed)`; budgets in 3.4.
- **Transparency:** alpha-test (cutout) for grass, leaf cards, and crisp 2D face decals (`alphaTest: 0.5`). Blended transparency only for water, clouds, haze, light shafts, and glow sprites.
- **One consistent material system per video.** Each character skin and key prop has one locked material; skin and key colors shift only through lighting.
- **Silhouette first:** every object and pose must read at phone size.

### 4.3 Characters and creatures
- **Proportions (two primary modes):**
  - `blocky-stylized` (default for dialogue, comedy, and character-driven shorts): ~3.8–4.5 heads tall, smooth cylindrical head with rounded top/jaw bevel, clean beveled rectangular torso and articulated limbs (shoulder, elbow, hip, knee pivots so arms bend naturally when raised or grappling), topped with rich sculpted 3D hair.
  - `heroic` (default for wide open-world adventure vistas): ~6.5–7 heads tall, slim torso, long legs, simplified anatomy, flowing layered garments.
  - `chibi` (3–4 heads, rounded-primitive build) only if the script asks.
- **Character Scale Archetypes:** `small` (0.75x), `standard` (1.0x), `tall` (1.25x), and `giant` (1.8x–2.2x, e.g., ogres, bosses, titans). Use scale contrast intentionally in two-shots to heighten comedy or tension.
- **Expressive 2D Decal Faces (`FaceDecal.tsx`):** Crisp, high-contrast vector/canvas-baked facial overlays mapped onto the front of the head (never tiny or low-contrast):
  - *Eye presets:* `normal` (bold white cartoon eyes with `faceInk` pupils/outlines, or clean dark dots for neutral/distant beats), `wide-shock` (large hollow white circles), `smug` (half-lidded angled lids), `angry` (sharp downward brow slant), `happy` (curved upward arcs).
  - *Mouth presets:* `neutral` (short subtle line), `smirk` (curved side grin), `flat-grimace` (wide straight line with corner ticks), `open-gasp` (tall rounded `mouthRed` or `mouthDark` shock oval), `smile-d` (wide cheerful D-shaped grin), `roar-fangs` (wide open shout with white lower fangs).
  - *Blinking & state swaps:* Automatic 4-frame blink every ~90–140 frames (seeded offset, suppressed during `wide-shock`). Expression presets **snap cleanly on story beats** (paired with a 2-frame head tilt or brow twitch), never mushy crossfades. Blank faces only if the script asks.
- **Sculpted 3D Hair (`HairMesh.tsx`):** 5–10 layered, swept, or spiky 3D locks forming a bold silhouette (messy bangs, side-swept fringes, top buns, spiky crowns) with painted top-light highlights (`tint(hair, seed, 0.15)`) so hair reads as rich 3D form rather than a flat cap.
- **Layered Clothing & Gear:** Hoodies (with hood collar, front pocket, drawstrings), medieval laced tunics, overalls, corsets/sleeves, belts, capes, scarves, and original props (bows, quivers, swords, shields, staffs, lanterns) in `ToonMaterial`. Cloth parts (capes, hair tips, bunting) sway deterministically with `windAt()` and character velocity.
- **Creatures and mounts (`Creature`):** smooth-shaded or stylized modular bodies with painted coat patterns, ribbon-segment manes and tails, phase-driven gaits (walk, trot, canter, gallop with root speed = stride length x phase rate so hooves never slide), and rider attachment at the saddle.
- **Readability:** rim light, outline, and minimum brightness. Characters are never lost as dark silhouettes, even at night. Distinguish cast members by hair silhouette, skin token, outfit color-blocking, and scale archetype.
- Every character takes `skin`, `outfit` (primary, secondary, accent), `hair` (color + style), `face` (`eyes`, `mouth`, `brows`), `scaleArchetype`, `proportions`, `gear`, `outline`, `position`, `rotation`, and an animation `state` with params.
- **Continuity:** a character keeps the same material, proportions, hair, and detail in every shot (4.9 F).
- Rigged glTF characters are allowed. Sample clips deterministically (3.2), then remap to `ToonMaterial` and add the outline.

### 4.4 Environment: open worlds, villages, and interiors
- **Open-World Terrain (`Terrain`):** a large subdivided heightfield from seeded fBm (closed-form, deterministic) with rolling hills, shallow valleys, and ridges, smooth normals, and **painted vertex colors** (lighter yellow-green on sunlit slopes, deeper blue-green in hollows, winding `pathDirt` ribbons, rock patches, darker wet tones near water).
- **Grass & Wildflowers (`GrassField`, `Flowers`):** instanced tapered grass tufts (3–7 blades each) with a `grassDark`-to-`grassLight` gradient, wind sway in the vertex shader from `windAt()`, subject-parting bend, and distance scale-fade (never pop). Wildflowers (`flowerWhite`, `flowerYellow`, `flowerBlue`, `flowerOrange`) scattered in drifts.
- **Trees, Rock & Mountains (`Trees`, `Rocks`, `Strata`, `Mesas`, `Mountains`):** rounded clumpy trees with top-lit gradients and backlight translucency; stratified cliffs and mesas with mossy tops; **4–5 stacked mountain ridge layers** mixed progressively toward `fog` (0.25 to 0.88) for aerial perspective.
- **Landmarks & Ruins (`Landmark`, `Ruins`):** every wide outdoor shot has a readable focal landmark (tower, shrine, arch, peak, weathered pillars with moss and optional `relicGlow`).
- **Village & Town Squares (`Building`, `Cobblestone`, `Bunting`, `Lamppost`):** half-timbered wood-and-plaster buildings (`plaster`, `woodDark`, `thatch`), cobblestone ground tiles with subtle `tint()` variation, stone staircases, wooden barrels/crates, lampposts, and overhead strings of colorful triangular **bunting flags** swaying gently in the wind.
- **Stylized Interiors (`Room`, `Lockers`, `Signage`, `ClassroomProps`, `WallClock`):** color-blocked walls (`wallTeal`, `floorCream`), checkerboard or wood-plank floors, rows of tinted lockers (`lockerMagenta`), overhead light panels, functional frame-driven wall clocks, desks/racks, and crisp diegetic signs/banners (e.g., team banners, periodic tiles, labels) rendered with clean original fonts. Keep signage in the upper ~45% of the frame so it never collides with captions.
- **Forest Clearings & Night Scenes (`ForestClearing`):** layered dark conifer/pine silhouettes framing a grassy clearing, warm ground/rim light pools around the action, and environmental storytelling props (scattered stones, arrows embedded in the turf).
- **Water, Sky & Clouds (`Water`, `SkyDome`, `Clouds`, `CloudShadows`):** calm ponds/lakes with depth gradient (`water` to `waterDeep`), ripple normals, and `waterFoam`; 3-stop sky gradient with sun glow; puffy cumulus and wispy cirrus drifting with `windAt()`; soft terrain cloud shadows (<= 18% darkening).
- **Ambient life:** distant bird flocks, butterflies, drifting pollen/dust motes, all closed-form paths from `random(seed)`.
- **Vertical-frame composition (two framing modes):**
  - *Vista / Travel mode:* Horizon at **~30–40% from the top**; sky and landmark break the horizon; midground subject at ~42–58% height; foreground grass/flowers frame the bottom.
  - *Dialogue / Character-Action mode:* Subject(s) fill **~50–80% of the vertical frame** (waist-up or head-to-knee), eye line at ~30–42% from the top; optional **foreground over-the-shoulder (OTS) character silhouette** anchors the bottom-left or bottom-right corner for depth; the **caption zone (60–75%)** sits over calm torso/floor/grass tones without high-contrast text or bright clutter directly behind the captions (8.2).
- **Three-layer depth rule:** every shot has a foreground element (grass, flowers, or OTS character shoulder/head), a clear midground subject, and a styled background (ranges, town facade, lockers/banners, or pine treeline).
- **Color story per shot:** <= 3–4 harmonious dominant hues plus 1–2 high-readability accents (Section 6).

### 4.5 Lighting and atmosphere
- **Rig (`Lights`):** one warm **sun** or clean interior **key** directional light (~35–55 degrees elevation; lower for morning/dusk); a **hemisphere** fill (sky/ceiling color from `fillLight`, ground/floor bounce from `shadowGrass` or warm floor bounce at ~0.35–0.5 of key intensity); a cool or warm **rim/back** light for characters; warm point lights for lanterns, fires, and glows (about 4–6 max, limited range).
- **Night & Dark-Scene Readability:** In Night or dark forest scenes, combine deep blue-black tree/sky silhouettes with **warm localized key/rim pools** around active characters so green, blue, and warm skin tones and clothing read crisply with high value separation.
- **Shadows:** soft (`PCFSoftShadowMap` or VSM), **low contrast** (shadow darkness ~0.35–0.5), tinted `shadowTint` or `shadowGrass`, never pure black. Fixed shadow map fitted to the shot's playable area plus frame-driven **blob/contact shadows** under characters, creatures, rocks, and props.
- **Fake AO is required:** vertex AO at contacts plus soft blob shadows under feet and props.
- **Sun glow & haze:** soft additive radial sprite at the sun position plus bloom; optional 3–6 soft light shafts (opacity <= 0.15) for morning-haze or forest-clearing shots. No lens-flare ghosts.
- **Atmosphere:** height- and distance-aware fog matched to `skyHorizon` on outdoor shots. The **morning-haze modifier** multiplies fog density by ~1.6–2, shifts horizon toward pale teal-white, raises sun glow ~1.5x, and lowers contrast.
- **No pitch black:** blacks are lifted to at least ~10–12% luminance.

### 4.6 Render look and post-processing
- `outputColorSpace` sRGB, `ACESFilmicToneMapping`, exposure ~1.0–1.15, set explicitly in `RendererSetup`.
- Anti-aliasing: `gl={{ antialias: true }}` plus SMAA. Edges and thin grass must not crawl when stepping frames (4.9 K).
- **Allowed, each only after passing the determinism check (3.2):**
  - soft **bloom** (threshold ~0.8–0.9, intensity ~0.35–0.65, wide radius) on sun, sky highlights, overhead lights, and emissives;
  - a stateless **color grade** (lifted blacks, warm highlights, teal-blue shadows, saturation +5–10%, contrast +3–5%);
  - vignette <= 0.2, deterministic ambient occlusion;
  - optional subtle far-plane haze.
- **Banned:** chromatic aberration, lens-flare ghosts, glitch effects, film grain (only the 1–2% seeded dither of 3.6 is allowed), TAA, any history-buffer effect, tilt-shift, glare heavy enough to wash out faces, and any motion blur not done by the sub-frame method (4.9 B).

### 4.7 Camera
- Perspective camera. Vertical FOV: dialogue/character shots 38–48, third-person hero shots 42–55, wide vistas 55–65, tight reaction close-ups 30–38. Keep distortion modest.
- **Shot vocabulary** (vary it across the video):
  - *Medium Close-Up (MCU) Reaction:* Waist-up or chest-up framing, subtle push-in or head-tilt follow on punchlines and expression snaps.
  - *Foreground Over-the-Shoulder (OTS) Crowd/Dialogue Shot:* Back of a foreground character's head and shoulder framing the lower-left or lower-right corner while looking toward the speaking/reacting subjects in the midground.
  - *Low-Angle Hero / Architectural Shot:* Camera pitched slightly upward (~10–18 deg) to give towering giants, school banners, clocks, or landmarks strong vertical presence.
  - *Action Two-Shot / Grapple Frame:* Dynamic diagonal framing capturing physical contact or scale contrast between two characters.
  - *Third-Person Follow Cam / Side Track:* Trailing behind/beside a walking, running, or mounted hero with damped spring lag (~6–12 frames).
  - *Wide Vista Reveal / Orbit:* Crane up over a ridge or slow orbit around a hilltop landmark.
- **Camera paths use `keyframes.ts` tracks** (monotone cubic interpolation), never chained per-segment lerps.
- **The camera is never fully still.** Holds get a slow breathing drift (about 0.5–1% scene scale per second). No handheld noise jitter.
- Moves are eased and motivated; cut on voiceover beats. Scale changes follow 4.9 E.

### 4.8 Animation principles
- Use **easing**, never linear motion, except for continuous rotation or drift. Favor `Easing.out(Easing.cubic)` and `Easing.inOut(Easing.quad)`.
- **Springs** for pops, expression snaps, and overshoot: damping 10–18, stiffness 120–200, mass 0.6–1.
- **Anticipation:** a 2–6 frame wind-up (slight crouch, lean back, or head tilt) before any big move or expression snap. **Follow-through and overlap:** hair, capes, scarves, and held props lag the body by 2–4 frames. **Subtle squash and stretch** (+/-5–8%) on jumps, landings, and comedic pops. Limbs move on **arcs**.
- **Expression & Pose Snaps:** On comedic or dramatic beats, snap `FaceDecal` presets (`open-gasp`, `smug`, `roar-fangs`) in sync with a crisp upper-body/arm pose change and a 4–6 frame spring settle.
- **Synchronized & Cascading Group Reactions:** When a twist or big line hits in a group scene, background NPCs snap into matching shock/reaction faces and raised arms either together or in a rapid 1–3 frame stagger across the crowd—never leaving bystanders frozen like statues.
- **Physical Interaction & Contact Poses:** When characters grapple, tackle, boost, or hold each other, lock hand/arm targets deterministically to the partner's shoulder/torso contact sockets so limbs connect cleanly without floating or clipping.
- **Secondary motion is mandatory:** breathing bob, blinking, idle sway on trees, hair, and cloth, weight shifts, head turns, and arm/leg swing during travel. A character is never a rigid mannequin for more than ~1 s.
- **Locomotion:** phase-driven walk/run cycles, torso bob at twice the step frequency, feet planted (root speed = stride length x phase rate; no sliding).
- **No perfect symmetry:** offset left and right limbs by a few frames; vary pose angles slightly.
- **Beat sync:** key actions and facial snaps land on word starts; anticipation begins 4–8 frames earlier.
- **Moving holds:** a comedic pose is held 12–20 frames with micro-motion (breathing, brow twitch, cloth sway), then transitions. Never a frozen pose.
- **Global wind field (`lib/wind.ts`):** `windAt(x, z, frame)` drives grass, flowers, trees, bunting, cloth, hair, clouds, and particles coherently across outdoor scenes.

### 4.9 Motion quality and smoothness rules (binding)
These come from reviews of delivered renders: frozen frames, bursty motion, strobing tunnels, white-flash transitions, scale pops, clipping, static diagram shots, and actions that were spoken but never shown.

**A. No frozen frames, no dead frames**
- Every shot moves in camera and/or subject for its whole length (moving holds, 4.8). Intentional freeze frames only if the script asks.

**B. Temporal aliasing and fast motion (no strobing)**
- Repeating patterns (rings, stripes, lockers, stairs, fences, tree rows, wheels, streaks, speed lines, checker patterns) must move **less than 25% of their spacing per frame**: `speedPerSecond <= 0.25 * spacing * fps`. Violations strobe or appear to reverse.
- Scroll repeating patterns with **one continuous phase**, `offset = (velocity * t) mod spacing` computed from the frame, never by respawning elements at changing random positions.
- Convey speed with camera movement, parallax, and a few **long, soft, consistent streaks** (length >= 3x their per-frame travel) that stream the same direction every frame and never flicker in and out. At the highest speeds, fade pattern contrast and use slightly irregular (non-periodic) spacing from `random(seed)`.
- **Sub-frame motion blur** on fast shots only: 4–5 samples per output frame, 180 degree shutter (`@remotion/motion-blur` or a custom accumulation with fractional frame inputs; verify the API against the installed version and the determinism check). State which shots use it.

**C. Cuts and transitions**
- **No bare hard cuts.** Every cut carries something across: a shared motion direction (e.g., a falling or lunging subject continues the trajectory), a match cut (same screen position, scale, and pose), an L-cut (the next scene's color or sound arrives a few frames early), a 3–6 frame overlapping dissolve, a camera whip or push-through with an eased 8–12 frame ramp, or a wipe behind a foreground occluder (a pass of swaying grass, a foreground OTS shoulder, a tree trunk, a cloud or haze bank). A cut on a word start with matching motion or reaction punch counts as a carry.
- **Banned:** white-flash, wash, or crossfade-through-light transitions; holding near-duplicate frames and then a one- or two-frame washed-out flash. A hitch followed by a flicker reads as an error. A plain crossfade between normal frames is allowed as one clean 8–12 frame dissolve.
- Aim for one shot change every 2–5 s; **never more than one per ~2 s (60 frames)** unless the script demands it.
- Plan the carry type for every cut (9, Step 2).

**D. Flashes**
- No single-frame full-screen flashes. An intentional in-story flash (camera, lightning, impact) is an eased envelope of **at least 4 frames** (quick rise, slightly longer decay), soft rather than harsh, and never more than 3 bright flashes per second.

**E. Scale and zoom changes**
- A "pull back through the scales" or "dive in" is **one continuous camera move**, eased in **log-scale** (zoom factor = `exp(lerp(...))`) so apparent speed stays constant. Hide scene swaps behind a motion-blurred ramp, a cloud/haze pass, or an occluding element.
- Keep depth precision healthy: scale near/far with camera distance, use `logarithmicDepthBuffer` when scale ranges are huge, offset coplanar surfaces >= 0.002.
- If the range is too large for one depth range (many orders of magnitude), split it into layered scenes and swap them behind an occluder inside the move as match cuts. **Never** replace the move with a chain of 3–4 jump cuts, and never chop the spoken sentence across them.

**F. Continuity (character, set, looping)**
- **Character:** match scale, screen position, and pose family across a cut, or use a transition that hides the change. A character must not jump from small and side-on to huge and front-on in one cut without an intentional reaction punch/carry. One locked skin/material per character; skin tone shifts only through colored lighting (watch for accidentally emissive or unlit skin).
- **Set and cast:** scenes depicting the same place at different times keep identical set dressing, cast, positions, and counts unless the script changes them on screen. NPCs keep a fixed position with small idle or reaction motion unless the script moves them; no unmotivated sliding. Blend limb-state changes over several frames to avoid jerks.
- **Looping:** unless the script says otherwise, the last frame closely matches the first frame's framing and composition so a looped playback does not jump.

**G. Action matches captions and audio**
- Any action named in the voiceover ("you jump in", "he tackles the giant", "everyone gasps") is **shown on screen** for about 0.4–0.6 s before or as the scene changes. Never hard-cut from the setup straight to the aftermath.
- When a cut lands inside a phrase, the caption chunk changes on that exact cut frame. No caption text carries one frame into a different scene by accident.

**H. Interaction with geometry (falls, entries, exits)**
- Aim trajectories at the target (hole, door, basket, grapple socket) with gravity or spring easing and orient the subject naturally (upright, lunging, or an intentional tumble).
- Never let a subject clip through ground or walls. Use depth masks, stencil, clip planes, or occluding rim geometry so the subject goes behind the rim or into the opening convincingly.

**I. Diagram, cross-section, and infographic shots**
- Never near-static for more than ~2 s. Show the key motion as a visible **path or trail** (damped curve, orbit line, arrow), exaggerate amplitude when the real scale is tiny, and scale small actors up about 2–3x so they stay readable.
- Add **labeled markers** at key moments (time stamps, distances, stages) when the script cites numbers.
- Compose the diagram's focal content in the upper ~58% of the frame. Move the composition, not the captions.

**J. Subject readability in dark or fast shots**
- The hero subject has a rim light and a minimum brightness so it never reads as a black silhouette. Verify on the rendered frame, not in the editor.

**K. Rendering stability**
- Fixed light and shadow camera (no swimming); no z-fighting; mipmaps and anisotropy on textures; no integer snapping of positions; no LOD popping. **Objects never pop in or out:** they appear via scale or opacity easing over >= 6 frames.
- **Grass and thin geometry:** dense thin blades alias and shimmer. Use alpha-tested, mipmapped cards (or alpha-to-coverage), widen blades slightly with distance, fade tuft scale to zero over a long distance band (no popping), keep tip-sway amplitude low, and use sub-frame motion blur on fast travel shots through grass. Verify by stepping frames and with `check-motion.mjs`.

**L. Continuous motion and frame accuracy**
- Velocity-continuous paths through every segment join (`keyframes.ts`); ease every speed ramp; `interpolate` with `extrapolateLeft/Right: 'clamp'`. No snapping.
- No duplicated or dropped frames (ffprobe frame count, 3.6).

### 4.10 Automated motion QA (required)
Run `scripts/check-motion.mjs` on the draft render (final must be checked at full resolution). It uses ffmpeg:
`scale=216:384,format=gray,tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=motion.txt`
(write to a **relative** filename; a Windows drive-letter path breaks the filter syntax).

It computes per-frame mean absolute difference and per-frame mean luma, and flags:
- **Frozen runs:** >= 6 consecutive frames with difference < 0.35, and total near-duplicate frames > 2%. Also any run of 4+ near-duplicate frames that is not an intentional hold.
- **Spikes:** frames where change exceeds ~3x the rolling median, and runs of >= 3 consecutive frames with difference > 15 (list frame numbers). Each must be a planned transition from the shot list with a carry (4.9 C), or be fixed.
- **Periodic spikes** (a repeating cycle of high change, e.g., every ~12 frames): strobing. Fix per 4.9 B.
- **Brightness jumps:** any frame-to-frame mean-luma jump > 30 levels outside planned cuts (flash errors; fix per 4.9 D).
- **Static stretches:** very low change for more than ~2 s on diagram/cross-section shots (fix per 4.9 I).

Then:
- Make a contact sheet (`scripts/contact-sheet.mjs`, one frame per ~1.5 s) and look at it.
- Inspect frames **on both sides of every cut** by eye for scale, pose, facial expression, skin-tone, and set-dressing continuity (4.9 F).
- Confirm the real bitrate with `ffprobe` (3.6).
- Paste the motion report summary into the delivery notes.

### 4.11 Optional game-UI overlay
Off by default. Only if the script asks for a "game footage" feel. Build an original `GameHud` kit piece (health pips, a small circular minimap with a heading arrow, clock and weather chips, a context-prompt strip), drawn in 2D over the canvas in palette tokens with soft outlines. Place it inside the safe zones of 8.2 and never overlap the caption block (the top corners suit health and minimap; skip the prompt strip if there is no room). Values are frame-driven data. No icons, fonts, or layouts copied from commercial games (IP rule, 4.1), and it must never reduce the hero's readability.

---

## 5. Principles (the quality bar)

1. **Clarity over complexity.** One idea per shot, understood in under a second.
2. **Expressive & lush, never busy or muddy.** Bold, readable faces and silhouettes in the focal zone; rich environmental detail in sets and near foreground; calm open space behind captions.
3. **Consistency.** Same palette logic, lighting rig, character proportions, facial decal language, and motion rules every video.
4. **Sync is sacred.** Visual beats and expression snaps land on voiceover beats. Captions match audio to the frame, and every spoken action is shown.
5. **Deterministic and reproducible.** Re-rendering gives an identical result.
6. **Readable on a phone.** Strong silhouettes, expressive faces, one clear focal point per frame, large punchy captions.
7. **Calm, continuous pacing.** Let shots breathe; every change is motivated and bridged (4.9 C).
8. **Motion is clean.** No strobing, no jitter, no frozen frames, no unexplained pops in scale, pose, or color.
9. **Alive in every frame.** Characters breathe, blink, react, and sway; worlds drift with wind; diagrams have visible, meaningful motion.
10. **Reuse over rebuild.** Kit first; new reusable pieces go back into the kit.
11. **Ship-ready.** The project runs and renders with the commands provided, with no placeholder errors.

---

## 6. Color palette

Define in `lib/palette.ts` and use only these tokens. Hex values are estimates tuned from the reference styles; keep the relationships and adjust by eye. A shot uses **one theme** (optionally plus the morning-haze modifier, or an Interior/Village set pairing). Where a token covers a large surface, define a **tone ramp** (`light`, `base`, `shade`). `tint(color, seed, amount)` derives small deterministic variations; `ink(color)` derives the outline color (darker, slightly bluer, more saturated, never pure black).

**Outdoor Themes**
| Token | Day (default) | Dusk | Night | Use |
|---|---|---|---|---|
| `skyTop` | `#4A9AE6` | `#4C5C9E` | `#0F1B40` | Sky zenith |
| `skyHorizon` | `#CFE8F7` | `#F4B98C` | `#2E4C80` | Sky at horizon |
| `fog` | `#C9E1F2` | `#D9A98F` | `#1F3560` | Haze, distant ranges |
| `grassLight` | `#A4D84A` | `#8AAE45` | `#3E7A5A` | Sunlit tips and slopes |
| `grass` | `#6DBE3C` | `#5E9A38` | `#2C5E48` | Ground base |
| `grassDark` | `#3F9A34` | `#3A7430` | `#1B3C34` | Hollows, blade bases |
| `shadowGrass` | `#1F6A52` | `#2A5A48` | `#112A2E` | Shade and bounce on grass |
| `shadowTint` | `#3E5A96` | `#4A4A88` | `#1A2450` | Shade on rock, stone, interiors |
| `foliage` | `#4A9A32` | `#3F7A2C` | `#1F4A3A` | Tree canopies |
| `foliageDark` | `#1F5A2A` | `#25502A` | `#12301F` | Canopy undersides, far groves |
| `keyLight` | `#FFF1D6` | `#FFB878` | `#A8C0FF` | Sun / moon / ceiling key |
| `fillLight` | `#A6CCF5` | `#8A82B8` | `#3E58A0` | Hemisphere sky / room fill |
| `sunGlow` | `#FFF3C8` | `#FFD09A` | `#C8D8FF` | Sun sprite, bloom tint |
| `water` | `#5FB4C6` | `#6A9AB0` | `#2A5A8A` | Shallows |
| `waterDeep` | `#2F7FA8` | `#3A6088` | `#14305A` | Depths |

**Morning-haze modifier** (applies on top of Day): `fog #D3ECE4`, `skyHorizon #DCEFE8`, fog density x1.6-2, sun glow x1.5, warmer key, lower contrast.

**Vibrant Interiors, Village & Expression Accents**
| Token | Hex | Use |
|---|---|---|
| `lockerMagenta` / `lockerMagentaShade` | `#C84B78` / `#8F3254` | Hallway lockers, interior trim |
| `wallTeal` / `wallTealShade` | `#2B9EB3` / `#1D6E7D` | Classroom/interior walls |
| `bannerYellow` / `bannerRed` | `#F5C832` / `#D63A32` | School banners, signs, bunting |
| `buntingBlue` | `#3B6FD4` | Festive flags, signage accents |
| `floorCream` / `floorTan` | `#EFE5CC` / `#C9B38C` | Checkerboard tiles, interior walls |
| `cobbleLight` / `cobbleDark` | `#A4ABB5` / `#6E7582` | Village cobblestones, stone stairs |
| `faceWhite` / `faceInk` | `#FAF9F5` / `#181A24` | Cartoon sclera, fangs, crisp face outlines |
| `mouthRed` / `mouthDark` | `#D92B2B` / `#4A141C` | Expressive open mouths, gasps |

**Land, rock, and structure**
| Token | Hex | Use |
|---|---|---|
| `cliff` / `cliffShade` / `cliffLight` | `#8C90A0` / `#5F6680` / `#B4B6BE` | Cliffs, mesas, spires |
| `mossCap` | `#6FAE4A` | Grassy and mossy rock tops |
| `rangeBlue` | `#6E86B0` | Base color of distant ridges before fog mixing |
| `ruinStone` / `ruinShade` | `#A8A292` / `#6E6A78` | Ruins, towers, standing stones |
| `pathDirt` / `pathDirtShade` | `#C98E52` / `#9C6A3C` | Dirt paths |
| `soil` | `#5A4330` | Banks, cut earth |
| `trunk` / `bark` | `#4A3322` / `#6A4A32` | Trunks, branches |
| `rimCool` | `#A9CCFF` | Rim and back light |
| `thatch` / `plaster` | `#D9B65C` / `#E8DFC8` | Village roofs and walls |
| `woodLight` / `woodDark` | `#B98A5A` / `#6E4B2F` | Wood, crates, barrels, timber beams |

**Sky and flora accents**
| Token | Hex | Use |
|---|---|---|
| `cloud` / `cloudShade` / `cloudWisp` | `#FBFAF2` / `#B8CDE6` / `#EAF3FA` | Cumulus top, cloud underside, cirrus |
| `flowerWhite` / `flowerYellow` | `#F6F3E8` / `#F5C934` | Wildflowers |
| `flowerBlue` / `flowerOrange` | `#5B8CE8` / `#F08A2E` | Wildflowers |
| `waterFoam` | `#EAF6F4` | Shoreline foam |

**Glows (emissive, also palette tokens)**
| Token | Hex | Use |
|---|---|---|
| `relicGlow` | `#49D6E0` | Ancient-tech and magic glow (cool) |
| `relicWarm` | `#FF9A3C` | Ancient-tech and magic glow (warm) |
| `windowGlow` / `lampGlow` | `#FFD98A` / `#FFC766` | Lit windows, lanterns, fire |
| `magma` / `core` | `#F08A2E` / `#FFD84A` | Lava, hot cores |

**Characters and creatures** (vary per character)
| Group | Tokens |
|---|---|
| Skin | `skinA #F2C29B`, `skinB #D9A074`, `skinC #B97B54`, `skinD #8A5535`, `skinGoblin #A8C84A`, `skinAzure #5FA8E8`, `skinCrimson #E04B3A` |
| Outfit cloth | `blue #2F5BD0`, `navy #1F2F6B`, `white #E6E8EB`, `cream #E8DCB8`, `yellow #E6C21F`, `orange #E67E22`, `red #D2403A`, `teal #2FA39A`, `green #4C9A4A`, `purple #7B55C9` |
| Leather and gear | `leather #7A4B2A`, `leatherDark #4A2E1C`, `metal #8C93A0`, `pantsNavy #1B2340`, `pantsGray #3A3F55`, `pantsBrown #5B4A3A` |
| Hair | `hairDark #1A1412`, `hairBrown #6A3B22`, `hairBlond #D8B25A`, `hairGray #C9CCD2`, `hairRed #9C3A22`, `hairOrange #E8641C` |
| Horse and animal coats | `coatBlack #2A2624`, `coatBay #8A4A24`, `coatChestnut #B5622A`, `coatCream #E6D6B0`, `coatWhite #EDE8DC`, `coatPatch #8A4B2A` |

**Captions:** `capText #FFFFFF`, `capHighlight #FFD83A`, `capStroke #000000`.

Palette rules:
- Per shot: **<= 3-4 harmonious dominant hues plus 1-2 accents**. The focal character(s) get the clearest silhouette and accent separation against the background.
- **Distance shifts color:** near is warm and saturated, mid is balanced, far shifts toward `fog` / `shadowTint` (4.4).
- Warm key against cool fill in every theme. Shadows are tinted (`shadowGrass` on grass, `shadowTint` elsewhere), never neutral black; light sides lean warm, shade sides lean cool.
- Subject-to-background luminance contrast must stay clearly visible on a phone (especially in Night/Dusk scenes).
- Emissive colors are palette tokens too.
- Do not add colors without adding them to `palette.ts` and listing them in the delivery notes.

---

## 7. Audio

### 7.1 Voiceover
- **AI-generated voice.** If I name a provider in the script prompt, use it. If not, default to a free or common TTS and tell me exactly how to generate the file (provider, voice, settings) so I can reproduce it. Prefer a TTS that returns **word-level timestamps** (e.g., ElevenLabs alignment, or an edge-tts library exposing word boundaries; verify the output and units), because it removes the Whisper step. If you cannot generate audio here, create `script.json` with the text split into beats and tell me where to drop `/public/audio/voiceover.wav` (or `.mp3` if that is what I supply).
- Voice default: clear, expressive, medium-brisk pace, neutral accent, no robotic monotony. Mention the voice you chose in your notes so it stays consistent across videos.
- Normalize loudness (about -16 LUFS final mix, peaks below -1 dBTP).
- **Order matters for caption sync:** generate the voice, trim leading/trailing silence (ffmpeg `silenceremove`), normalize, export WAV, and only THEN generate caption timings (8.4). Any later audio change means regenerating the timings.
- Pacing requested in the script prompt (e.g., "brisk, no long gaps") is applied at generation time and by trimming silence, never by speeding up the audio afterward unless timings are regenerated from the sped-up file.

### 7.2 Music / placeholder
- A placeholder track is acceptable. If none is supplied, use `/public/audio/music-placeholder.mp3` or wire the component so a track drops in without code changes. Never use copyrighted music.
- Music sits well under the voice (about -22 to -26 dB relative to VO). Fade in ~0.5 s, fade out ~1 s.

### 7.3 Implementation
- Use Remotion's audio component from the installed version, with `staticFile()`. Volume fades via `interpolate` on the frame.
- Total duration = voiceover length plus a short tail (~0.5-1 s).
- Optional sound effects only if supplied. Do not invent them.

---

## 8. Captions

### 8.1 Behavior
- **Word-by-word highlighted:** the active phrase is visible; the **currently spoken word** is highlighted (`capHighlight #FFD83A`, scale ~1.08-1.12x with a quick spring); the others are `capText #FFFFFF`.
- **1-3 words per chunk** by default for brisk narrative/comedy narration (up to 4-5 words for slower exposition), broken at natural phrase or punchline boundaries so single impact words ("world", "stops", "deal", "ground") land with maximum clarity.
- Word timings come from **real timestamps of the exact audio file that gets rendered** (8.4). Estimated timings are not acceptable for delivery unless no audio exists yet (8.4, step 5).
- The text shown is the **script text**, not the speech-to-text transcript (8.4, step 3).
- Timings live in the video's `captions.json` (word, start ms, end ms, plus metadata). Captions read from data only.
- Use `@remotion/captions` (`createTikTokStyleCaptions` or equivalent) where it fits.

### 8.2 Layout and safe zones (vertical)
- Captions sit in the **lower-middle**, between ~62% and 74% of the height, centered, with >= ~80 px side margins.
- Avoid the bottom ~20% and the right ~12% (platform UI).
- **The caption block has one fixed position for the whole video.** Its y position never changes between chunks or shots.
- Compose character faces and primary action in the upper ~60% of the frame, and keep the area behind the captions calm (solid torso/clothing tones, open floor, or soft grass—never busy signs or facial eyes/mouths covered by text). On diagram, cross-section, and infographic shots, the focal content stays in the upper ~58% (mandatory): move the composition, not the captions.

### 8.3 Typography and layout integrity
- Bold, rounded, highly legible sans-serif (Poppins ExtraBold or Montserrat ExtraBold via `@remotion/google-fonts`). Load fonts the Remotion way so renders are deterministic.
- ~68-86 px at 1080 wide. Sentence-case or lowercase punchy styling (consistent across the video).
- Thick dark outline (`capStroke`, ~8-12 px via text stroke or layered shadow) plus a soft drop shadow. No background boxes by default.
- Chunks animate in with a short spring (pop or fade-up, ~4-6 frames) and out cleanly. No flicker between chunks.
- **Spacing and layout integrity (binding):**
  - Lay out the **entire chunk once**. Render each word as its own `inline-block` with an **explicit gap** (flex with `gap: 0.28em`, `{" "}`, or a fixed margin), never relying on whitespace between inline-blocks and never dropping the space when the highlight color changes.
  - Only **color** and a `transform` scale change per active word. Nothing about layout, font weight, letter spacing, or stroke width changes on highlight, and the chunk container is sized from the unscaled text so the line never shifts.
  - Fix the caption block's **height** for 2 lines and anchor it by a constant top (or bottom) y, so a one-line chunk and a two-line chunk occupy the same slot.
  - Measure with `@remotion/layout-utils` (`measureText`) where wrapping needs to be predicted, and cap line width so a chunk never wraps into a tall block that reaches over the action.
  - Keep the highlight style identical for every word (same color, same scale, same spring).

### 8.4 Timing pipeline (where most sync problems come from)
Captions drift when timings come from the wrong place. Follow these steps **in order**:
1. **Lock the audio first.** Generate the voiceover, then do all processing (trim silence, normalize) BEFORE any alignment. Save as `/public/audio/voiceover.wav`. Prefer WAV (MP3 padding adds tens of ms). **Never align one file and render another.** If the audio changes, regenerate the timings.
2. **Get word-level timestamps from that exact file**, in this order:
   - a. The TTS provider's own word/character alignment (most accurate).
   - b. Whisper via `@remotion/install-whisper-cpp` with token-level timestamps, converted with `toCaptions`. Whisper needs 16 kHz mono WAV: make a temporary resampled copy for transcription only (ffmpeg `-ar 16000 -ac 1`) and render with the master. Use at least a `small` model (`small.en`/`medium.en` for English).
   - c. Forced alignment of the known script against the audio, if a tool is available.
3. **Display the script text, not the transcript.** Use speech-to-text for TIMING only: normalize both script and transcript (lowercase, strip punctuation, expand numbers to words), align them as sequences, copy timings onto the script words, interpolate timings for unmatched script words, and log every mismatch.
4. **Write `captions.json`** as `{ audioFile, audioDurationMs, timingSource, words: [{ text, startMs, endMs }] }` with `timingSource` of `"tts-alignment"`, `"whisper"`, or `"forced-alignment"`. Generate it with `scripts/make-captions.mjs` (runs on Windows; one command to re-run whenever the audio changes).
5. **Estimated timings are a last resort**, only when no audio exists yet. Mark `timingSource: "estimated"`, put a warning at the very top of the delivery notes, and do not call the captions synced.
6. **Close small gaps:** set each word's end to the next word's start when the gap is under ~200 ms, so the highlight never goes dark between words. Keep longer gaps (real pauses).

### 8.5 Render-time sync mechanics
- One helper in `lib/timing.ts`: `msToFrame(ms) = Math.round(ms / 1000 * fps)`. Use it everywhere; never hand-compute frames.
- Active word: `absoluteMs >= startMs && absoluteMs < endMs`, with `absoluteMs = frame / fps * 1000`. `useCurrentFrame()` is **local** inside a `<Sequence>`; add the Sequence's start frame back so you always compare against absolute audio time.
- The voiceover starts at frame 0 with no trim or offset, unless the caption data was generated with the same offset.
- One global `CAPTION_OFFSET_MS` (default 0) in `lib/timing.ts` shifts every caption (positive = later). It is for final calibration only. **Never fix sync by editing individual words.** If highlights feel late, try -40 to -80 ms; slightly early feels locked on, late reads as lag.
- The active-word pop is a spring of 6 frames or fewer. Never animate layout.

### 8.6 Chunking for fast narration
- **1-3 words per chunk** for brisk comedy/dialogue voices (up to 4-5 for slow narration). Break at punctuation, punchlines, and phrase boundaries; never end a chunk on a weak word ("a", "the", "of", "to").
- A chunk stays visible from its first word's start until the next chunk begins (hold through short gaps), minimum ~350 ms. Merge chunks that would be shorter unless a single word carries a deliberate comedic beat.
- With `createTikTokStyleCaptions`, start with `combineTokensWithinMilliseconds` ~500-700 for punchy 1-3 word chunks and tune.
- Max 2 lines per chunk, ~16 characters per line at 68-86 px.

### 8.7 Sync verification (required before delivery)
1. **Judge sync on a rendered MP4**, not in Studio (Studio audio is not frame-accurate). A half-scale draft is fine.
2. **Debug mode:** a `debugCaptions` prop draws (outside the caption zone, top-left) the current ms, the active word index, and a tick on each word start.
3. **Sync report** (printed by `make-captions.mjs`, pasted into the delivery notes): word count, timing source, audio duration vs. last word end (within ~300 ms after trimming), words shorter than 60 ms or longer than 1.5 s (investigate each), script words with no transcript match, displayed script words in order equal to script word count, and the `CAPTION_OFFSET_MS` used.
4. **Calibration** on the first ~5 s:
   - Consistently early or late by a fixed amount: adjust `CAPTION_OFFSET_MS` once.
   - Error GROWS over the video: audio and timestamps come from different files or sample rates. Regenerate from 8.4 step 1.
   - Error varies randomly word to word: alignment quality. Use TTS alignment or a larger Whisper model.
5. **Text integrity test:** confirm the rendered caption text, joined chunk by chunk, equals the script text with correct spaces between every word. Spot-check stills where the highlight changes and where chunks switch, and confirm the caption block never moves vertically.
6. Report the timing source, the offset, and the sync report in the delivery notes.

---

## 9. Standard operating procedure

When I send this file plus a script, do the following **in order**.

**Step 0: Preflight.** Check for `/src/kit` (3.5). Confirm node, ffmpeg, and ffprobe work. Note anything missing once and continue.

**Step 1: Parse the script.** Break it into beats (one idea or comedic/dramatic turn per beat) with approximate durations. Identify characters (proportions, scale archetype, hair, outfits, key facial expressions), props, set locations (meadow, village square, interior, night clearing), tone, and the motion risks of 4.9 (huge scale changes, fast repeating patterns, falls/grapples, diagram shots).

**Step 2: Produce a short plan before building** (keep it compact):
- **Shot list:** for each shot, the framing type (MCU reaction, foreground OTS, low-angle, wide vista, action two-shot), subject, camera move, theme/set, characters/props, facial expressions, and the voiceover line it covers.
- **Cut list:** for every cut or scene change, the carry type (shared motion direction, match cut, L-cut, dissolve length, whip/push-through, foreground-occluder wipe) and what is matched (scale, screen position, pose). Mark scale-change moves and how each is handled (4.9 E).
- **Action & Reaction check:** each action or emotion the voiceover names and the shot beat (plus crowd reaction or facial snap) that shows it.
- **Fast-motion shots:** how each avoids strobing (spacing/speed numbers, streaks, motion-blur samples).
- **Look setup:** theme (Day, Dusk, Night, or Interior/Village) plus haze modifier if any, key/sun direction, wind direction, the landmark or architectural anchor for each shot, horizon/eye-line height per shot, and which subjects get outlines.
- **Kit inventory:** what already exists, what you will add. **Assets** needed (and which fall back to primitives).
- Assumptions and decisions on anything the script left open.
- Any genuinely blocking question. Ask only if you truly cannot proceed; otherwise decide and flag it.

**Step 3: Build, in this order:**
1. Audio and caption timing first (7.1, 8.4); read the sync report before building visuals that depend on timing.
2. Kit additions (reusable pieces go in `/src/kit`): `palette.ts` (themes, interior/village/expression accents, `tint()`, `ink()`), `Figure.tsx`, `FaceDecal.tsx`, `HairMesh.tsx`, props, interiors/architecture/world, lighting rig, camera rig, transitions, captions, audio.
3. **Tier 1 scenes** (must-haves; if the script has no tiers, the core story beats), then a **draft render** and QA (Step 4). Only then add Tier 2/3 extras, keeping each tier shippable.
4. Final render.
Drive every animation from the frame (3.2). If you have file tools, write real files; otherwise output each file in a separate, clearly labeled code block with its full path. No "rest of code here".

**Step 4: Test render, QA, and self-review:**
- Run the checklist (Section 10).
- Run `check-motion.mjs` (4.10), `check-determinism.mjs`, the sync verification (8.7), and the ffprobe verification (3.6). Fix failures first.
- Render stills at the midpoint of every shot and at every transition, and look at them (composition, facial readability, caption spacing, lighting, empty areas, continuity on both sides of each cut).

**Step 5: Deliver:**
- Short summary: what was built, duration in seconds and frames, draft seconds-per-frame.
- Exact commands (Windows-safe): install, preview, draft render, final render.
- The sync report, the motion report, and the verified bitrate.
- Assumptions, estimated timings, placeholders, new colors, new kit pieces, `ASSETS.md` additions, and required CC-BY attributions.
- How to drop in audio or replace placeholders.

**Step 6: Propose spec updates** (Section 11). Always.

If I later send feedback on a render, treat each point as a bug or improvement, fix it, then run the self-improvement protocol on anything that generalizes.

---

## 10. Pre-delivery checklist

Fix every failure before delivering.

**Technical**
- [ ] 1080x1920 @ 30 fps; duration computed from audio; ffprobe shows `yuv420p`, the expected frame count, and a real bitrate that is reported (10-15 Mbps expected on detailed scenes).
- [ ] No `useFrame`, `Math.random`, `Date.now`, timers, TAA, history-buffer effects, or other non-deterministic code in anything visible; every helper used passed `check-determinism.mjs`.
- [ ] All `@remotion/*` packages share one pinned version; Chromium GL set to `angle`.
- [ ] External assets are shipped in `/public`, logged in `ASSETS.md`, CC0 or CC-BY only; fonts load the Remotion way; frame 0 renders fully loaded.
- [ ] Shadow camera bounds, fog, light intensities, and post-effect strengths are set (no blown-out or pitch-black frames).
- [ ] Runs in `npx remotion studio` and renders with the provided commands without errors.

**Visual**
- [ ] Matches the "Stylized Character-First & Painterly World" target (4.1): soft 3-band cel shading, soft outlines on characters/hair/hero props, expressive 2D decal faces, sculpted 3D hair, and vibrant, readable sets (open meadows, village squares, interiors, or night clearings). No photoreal PBR, no chrome, no hard-black shadows, no muddy dark frames.
- [ ] **No game IP:** every character, creature, landmark, sign, symbol, UI element, and font is original; nothing extracted or closely recreated from a commercial game.
- [ ] Every shot has clear 3-layer depth (foreground grass or OTS shoulder/head, midground subject, styled background), an architectural or landscape anchor, and calm low-contrast tones behind the caption zone.
- [ ] Outdoor scenes use the single wind field coherently across grass, flowers, trees, bunting, cloth, hair, clouds, and particles; 4-5 aerial-perspective mountain layers get lighter and bluer with distance.
- [ ] Warm key + cool/colored fill + ground bounce + soft tinted shadows + rim light on characters + contact shadows; blacks lifted to >= ~10-12% luminance; night scenes retain clear character value separation.
- [ ] All colors come from `palette.ts` (including emissive, face decals, `tint()`, and `ink()` results).
- [ ] Characters and creatures use `ToonMaterial`, a soft outline, sculpted 3D hair, crisp `FaceDecal` expressions (eyes + brows + state-driven mouths), pivot groups, swaying cloth, and show anticipation, follow-through, and secondary motion.

**Motion**
- [ ] `check-motion.mjs` passed: no frozen runs, near-duplicate frames <= 2%, every flagged spike is a planned transition, no periodic spikes, no unexplained brightness jumps.
- [ ] No strobing: repeating-pattern travel per frame under 25% of spacing; streaks consistent; fast shots use sub-frame motion blur or soft streaks.
- [ ] Every cut carries motion, a match, an L-cut, a dissolve, a whip, or a foreground-occluder wipe; no hold-then-flash or white-wash transitions; at most one shot change per ~2 s.
- [ ] No single-frame flashes; any flash is an eased envelope of at least 4 frames, at most 3 per second.
- [ ] Every action or reaction named in the voiceover is shown before or at the scene change (including synchronized/cascading crowd reactions and expression snaps); captions change on cut frames.
- [ ] Scale changes are one continuous log-scale move (or layered match-cut swaps hidden behind an occluder), never chained jump cuts.
- [ ] Characters keep scale, pose family, material, hair, and skin tone across cuts; set dressing and cast stay consistent across scenes of the same place; first and last frames match for looping unless the script says otherwise.
- [ ] No clipping through geometry; falls, entries, and physical grapples are aimed, eased, and anchored/masked properly.
- [ ] No shadow swimming, z-fighting, popping objects, or edge crawl when stepping frames.
- [ ] Diagram shots have visible paths/trails/markers and stay above the caption zone.
- [ ] Camera paths are velocity-continuous and the camera is never fully still.

**Audio and captions**
- [ ] Voiceover and music present or wired for drop-in; music well below the voice.
- [ ] `captions.json` was generated from the exact `voiceover.wav` that is rendered (same file, after trimming and normalizing).
- [ ] Caption text matches the script text with correct spaces between every word; no fused or reflowing words on stills; every script word displayed in order.
- [ ] Caption block has a fixed position and fixed 2-line height and never moves or reflows when highlights change; chunks are punchy (1-3 words for brisk narration).
- [ ] Sync was checked on a rendered MP4; the sync report and `CAPTION_OFFSET_MS` are in the delivery notes.
- [ ] Highlight never goes dark between words; no chunk under ~350 ms; captions stay in the safe zones with a strong outline.
- [ ] Estimated timings are not used, or are flagged at the top of the notes.

**Process**
- [ ] Plan included a shot list, a cut list with carry types, and an action/reaction check.
- [ ] Assumptions, placeholders, new colors, and new kit pieces are listed.
- [ ] Exact commands provided; spec-update proposals included.

---

## 11. Self-improvement protocol

This file gets better over time. A fresh chat cannot edit my copy, so:

1. **At the end of every video task**, after delivering, add a section titled **`Proposed spec updates`**.
2. Each proposal is a **single line**, pasteable into Section 12:
   `- [YYYY-MM-DD] [Tag] Rule, written as an instruction. (Why: one short reason.)`
   Tags: `Style`, `Tech`, `Audio`, `Caption`, `Camera`, `Process`, `Palette`, `Motion`, `Smoothness`, `Assets`.
3. Proposals must be **general and reusable**. Never include anything specific to one video's story, characters' names, or script content.
4. Propose updates when you notice: a bug you had to work around, a technique that clearly worked better, an ambiguity or contradiction in this spec, a recurring correction from me, a missing default you had to invent, or a **reusable component worth adding to the starter kit**.
5. If nothing generalizable came up, say "No spec updates this time." Do not pad.
6. Flag **conflicts or outdated rules** in the spec (e.g., a library API changed) and propose corrected wording.
7. If Section 12 has grown past ~25 entries, propose a **consolidation**: a merged rewrite to replace Section 12, folding rules into the main sections where appropriate. Bump the spec version in the proposal.
8. I decide what gets added. Only entries actually in Section 12 are binding. Do not treat your own proposals as rules until I include them.

---

## 12. Learnings

Binding rules added over time. Newest knowledge. Overrides older sections on conflict.

<!-- Paste approved entries below, newest at the bottom. Format:
- [YYYY-MM-DD] [Tag] Rule. (Why: reason.)
-->

- [2026-12-02] [Style] For narrative, comedy, and dialogue shorts, use character-first vertical framing (waist-up MCUs, foreground OTS silhouettes, low-angle shots), `blocky-stylized` modular proportions with sculpted 3D hair, crisp state-driven 2D expressive faces (`FaceDecal` with eyes, brows, and mouths), synchronized/cascading crowd reactions, and punchy 1-3 word captions while retaining soft cel shading (`ToonMaterial`). (Why: reference animations proved that expressive faces, group reactions, foreground OTS framing, and vibrant readable interiors/villages communicate emotion far faster on mobile than tiny figures in empty vistas.)
- [2026-11-05] [Style] For open-world adventure vistas, use the painterly open-world look described in 4.1 (soft cel shading, wind-swept grass, layered atmospheric ranges, painterly sky, bloom, no diorama tiles or tilt-shift). (Why: establishes the soft cel-shaded rendering pipeline and atmospheric depth rules.)
- [2026-10-29] [Motion] Keep per-frame travel of any repeating pattern under 25% of its spacing, scroll it on one continuous phase, and use long soft streaks plus sub-frame motion blur for extreme speed. (Why: a fast tunnel fall strobed with a wagon-wheel effect and read as jitter.)
- [2026-10-29] [Motion] Show every action the voiceover names on screen for about 0.4-0.6 s before the scene changes, and change the caption on the exact cut frame. (Why: "you jump in" was spoken and captioned but the jump was never shown.)
- [2026-10-29] [Motion] Implement scale changes (room to planet, dive in, pull back) as one continuous log-scale camera move, or as layered match-cut swaps hidden behind an occluder when depth range forbids it, never as a chain of jump cuts. (Why: a zoom-out was three hard cuts and chopped the sentence being spoken.)
- [2026-10-29] [Motion] Never use a bare hard cut, a white-flash/wash transition, or a hold-then-flash: carry motion across, use a match cut, an L-cut, a 3-6 frame dissolve, a whip, or one clean 8-12 frame crossfade. Any intentional flash is an eased envelope of at least 4 frames. (Why: near-duplicate holds, one-frame white flashes and abrupt cuts read as render errors.)
- [2026-10-29] [Motion] Keep each character's scale, pose family, and material continuous across cuts, with one locked skin material tinted only by lights, and always add secondary motion. (Why: the character popped in size, pose and skin tone, and drifted as a rigid sprite.)
- [2026-10-29] [Motion] Aim falls and entries at the target with gravity easing and mask them at rims (depth mask or clip plane) so subjects never clip through ground. (Why: the character landed flat and sank through the ground as a black silhouette.)
- [2026-10-29] [Motion] Keep diagram and cross-section shots alive with visible paths or trails, 2-3x larger actors, and labeled time markers, composed in the upper ~58% above the caption zone. (Why: a static planet shot with tiny figures and captions over its center communicated nothing for seven seconds.)
- [2026-10-29] [Caption] Render each caption word as its own inline-block with an explicit gap, change only color and transform on highlight, and anchor the caption block at a fixed position and 2-line height. (Why: spaces disappeared on highlight color changes and lines shifted as words were added.)
- [2026-10-29] [Tech] Render finals at CRF 16 (or 10-15 Mbps) and verify the real bitrate with ffprobe. (Why: about 3.5 Mbps made fine lines and high-contrast motion shimmer and macroblock.)
- [2026-10-29] [Process] Run scripts/check-motion.mjs on every test render and inspect frames on both sides of every cut before delivery. (Why: strobing, duplicate-frame holds and flash glitches were only found by frame-difference analysis after rendering.)
- [2026-10-29] [Process] Keep set dressing and cast identical across scenes of the same place, and match the last frame to the first for looping unless the script says otherwise. (Why: the dig site and cast changed between scenes and the end frame did not match the start.)
- [2026-10-30] [Tech] Verify the output pixel format with ffprobe and force `--pixel-format=yuv420p`. (Why: a render came out `yuvj420p` and some players showed shifted contrast.)
- [2026-10-30] [Smoothness] Never leave frozen frames: every shot moves in camera and/or subject for its full length, and the motion QA script must show no run of 6+ frozen frames. (Why: about 14% of frames in a delivered render were frozen.)

---

## 13. Defaults at a glance

- 1080x1920, 30 fps, H.264 `yuv420p`, CRF 16 final (verify real bitrate, ~10-15 Mbps expected), AAC ~192 kbps, Chromium GL `angle`
- Three.js via `@remotion/three`; everything frame-driven and deterministic; every helper must pass the determinism check
- Reuse `/src/kit` first; glTF assets only from CC0/CC-BY sources with primitive fallbacks; log everything in `ASSETS.md`
- **Visual direction:** Soft 3-band cel shading (`ToonMaterial`), soft outlines on characters/hair/hero props, sculpted 3D hair, crisp state-driven 2D expressive decal faces (`FaceDecal`), and vibrant, readable sets (open meadows, village squares, school/room interiors, night forest clearings); original IP only
- Warm key + cool/colored fill + ground bounce + soft low-contrast tinted shadows + rim light + fixed shadow map and blob contact shadows + fake AO + local emissive glows; ACES tone mapping; soft bloom and stateless color grade; no tilt-shift
- Day theme by default (Dusk, Night, morning-haze modifier, and vibrant Interior/Village sets available); 3-4 hues + 1-2 high-readability accents per shot; tone ramps, `tint()` and `ink()`
- Characters: `blocky-stylized` (default for narrative/comedy) or `heroic` (wide vistas), scale presets (`small` to `giant`), layered clothing, crisp 2D eyes + brows + mouths, pivot groups, locked materials, swaying cloth and hair, anticipation, expression snaps, cascading group reactions, contact-socket grapples, moving holds
- Camera: keyframe tracks (velocity-continuous), never fully still, MCU reactions, foreground OTS framing, low-angle shots, action two-shots, follow cams with damped lag, clear calm zone behind captions
- Smoothness: no frozen frames, no bare hard cuts, no flash/wash transitions, no strobing (travel under 25% of spacing), sub-frame motion blur on fast shots, scale changes as one log-scale move, every spoken action/reaction shown, diagram shots stay in motion above the caption zone
- Captions: word-by-word highlight (`#FFD83A`), punchy 1-3 word chunks by default, lower-middle, fixed position and 2-line height, explicit word gaps, no reflow, thick outline, safe zones; timings from the exact rendered WAV (TTS alignment, else Whisper); script text on screen; sync verified on a rendered MP4
- Motion QA script run on the render; ffprobe verification; stills at every shot midpoint and transition
- AI voiceover (prefer TTS with word timestamps) + placeholder music well under the voice
- Plan (shot list, cut list, action/reaction check) first; audio and captions first; Tier 1 draft before extras; self-review with checklist; deliver with commands; propose spec updates
