# Builder-Critic Playbook (three.js)

A studio playbook for an AI agent that builds a browser 3D scene or game in three.js by writing the code itself (Vite or plain ES modules, a dev server, and a browser verification script), plus a separate review pass and an adversarial critic, with a human feel-gate. This is not a human using a text editor with AI help.

**Document date:** 6 December 2026, America/Chicago
**Status:** Research complete. This is not an install, purchase, or sign-up guide. Stand it up later only after the owner approves.
**Sibling playbooks:** [Godot](godot-playbook.md), [Blender](blender-playbook.md), [Combo pipelines](combo-pipelines-playbook.md), [Unity](unity-playbook.md), [Unreal](unreal-playbook.md), [Game stack decision tree](game-stack-decision-tree.md), [Index](README.md).

**Evidence labels used below**

- **Source [Tx]:** stated by official docs, a repository, or a public post, with the numbered link in the Sources section at the end.
- **Secondary:** a search summary or third-party article that I could not confirm against a primary page.
- **Inference:** a reading of the sources, not stated in those words.
- **Recommended:** studio practice proposed here. It is not sourced and not a quote.
- **Reconstructed:** a prompt, checklist, or format assembled for reuse, adapting the Godot, Unity, and Unreal playbooks. It is not a verbatim quote from anyone.

---

## 1. At a glance

- **three.js is the default for a browser 3D showcase or a code-first 3D game.** The most impressive solo agent-built games in an earlier studio review were browser three.js games. A 27-second storm-and-canoe clip posted by @ramijayd on 6 December 2026 is a live three.js scene written by an AI coding model from a short prompt, not a generated video (the post text was read; the video was not watched) [T19].
- **No engine install and no editor MCP.** The agent writes ES modules, runs a Vite dev server, and proves the result in a real browser. `WebGPURenderer` uses WebGPU when the browser supports it and falls back to WebGL 2 automatically [T1].
- **Pin the library.** As of 6 December 2026 the latest release is **r187** (`three@0.187.0`, 30 October 2026). The r188 milestone was still open, due 16 December 2026 [T2][T3][T4]. Releases rename APIs often; pin the version in `package.json`.
- **Mac mini.** Feasible and comfortable. Node.js is already present on the reference machine. See section 17.

---

## 2. When to choose it

Follow the [game stack decision tree](game-stack-decision-tree.md). **Recommended** leaves of that tree that land here:

| Situation | Route | Why three.js |
|---|---|---|
| Showcase or cinematic that should live as a link | Browser code-only showcase | A one-shot scene is code, needs no GPU rental, and ships as a static page |
| Playable browser 3D game (action, arcade, small adventure) | Browser 3D game | Agents read and test the code; sharing is a URL; visual control is high |
| Browser 3D with heavy RPG, sim, or inventory systems, and not a jam | Prefer Babylon.js 9 | More GUI, physics, and inspector tools are built in |
| Browser 2D | Phaser 4, not this playbook | |
| Desktop, mobile-native, or console | Godot, Unity, or Unreal, not this playbook | |
| Showcase that must be a video file | Blender render, not this playbook | |

**Runner-up inside the browser 3D leaf:** PlayCanvas when a hosted visual editor and team editing matter more than a code-only agent flow.

---

## 3. What the agent controls and how

There is no official three.js MCP server and none is required. The agent controls a git repo of source files.

| Surface | What the agent does | How it is proved |
|---|---|---|
| Source | Writes `index.html`, ES modules, TSL nodes, CSS, and static assets | `git diff`; a lint or typecheck if TypeScript is in use |
| Dev server | Runs Vite (`npx vite`) or a static server for the import-map setup | The URL loads; the console is clean |
| Browser | Opens the page, waits for a first presented frame, captures PNGs, records a short clip, reads `renderer.info`, and collects console errors | A verification script (section 11) writes logs and images |
| Build | `npx vite build` | The `dist/` output serves without 404s or missing chunks |

**Inference.** This is closer to the Godot headless-and-tests route than to an editor-MCP route. The critic can read every line. That is an advantage, if the builder is honest about what the browser actually drew.

---

## 4. Stack and setup on the Mac mini

Do not install, buy, or sign up for anything until the owner says to proceed.

**Current versions, checked on 6 December 2026.**

| Piece | Version or fact | Source |
|---|---|---|
| three.js | r187, npm `three@0.187.0` (30 October 2026). r188 not released | [T2][T3] |
| Import for the modern renderer | `import * as THREE from 'three/webgpu'` and TSL from `'three/tsl'` | [T1] |
| Fallback | `WebGPURenderer` uses WebGPU by default and WebGL 2 when WebGPU is missing. `forceWebGL: true` forces the fallback for tests | [T1] |
| Init | WebGPU is asynchronous. Prefer `renderer.setAnimationLoop(...)`. Call `await renderer.init()` if the loop is managed by hand or the renderer is used during setup | [T1] |
| Post-processing | `THREE.RenderPipeline` and TSL nodes. `EffectComposer` is not supported on `WebGPURenderer`. Tone mapping and color-space conversion are applied at the end of the chain unless `outputColorTransform` is set to `false` | [T5][T6] |
| Custom materials | `ShaderMaterial`, `RawShaderMaterial`, and `onBeforeCompile` are not supported on `WebGPURenderer`. Use node materials and TSL | [T1] |
| Vite | 8.4.1 (2 December 2026) was current on npm. Official three.js installation recommends Vite plus `npm install three` | [T7][T8] |
| Node on the reference Mac mini | Node v22.22.0, npm 10.9.4, Homebrew `npx` (read-only check, 6 December 2026) | measured |
| WebGPU in browsers | Full in Chrome (including Android) and Safari on iOS and iPadOS 26; desktop Safari partial; Firefox enabled by default on Windows and Apple Silicon macOS, partial elsewhere | [T9] (Can I use and implementation status) |

**Recommended project layout.**

```text
package.json          # pin "three": "0.187.0"; Vite as a devDependency
vite.config.js        # base path for the public Games URL, decided at ship time
index.html
src/
  main.js             # renderer, loop, resize
  scene.js            # lights, environment, objects
  post.js             # RenderPipeline and TSL effects
  audio.js            # Web Audio graph
  camera.js           # path and easing
  probe.js            # writes renderer.info and frame times when ?probe=1
public/
  assets/             # glTF, KTX2, HDR, audio; plus Draco and Basis decoder files
tools/
  verify.mjs          # Playwright (or equivalent) capture and console check
  perf-report.mjs     # reads probe output; never types metric literals
handoff/
AGENTS.md             # short; long agent manuals have been truncated in other studio work
```

**Recommended order when approved:**

1. In a new folder, `npm install --save three@0.187.0` and `npm install --save-dev vite@8.4.1` (or the current Vite 8.x, pinned). Confirm `npx vite` serves a blank page [T8].
2. Scaffold `WebGPURenderer` with antialiasing, `setPixelRatio` capped (start at `Math.min(window.devicePixelRatio, 2)`), `setAnimationLoop`, and a `forceWebGL` query flag for fallback tests [T1].
3. Log the active backend (WebGPU or WebGL 2) into the probe payload so critics can see which path ran.
4. Add `tools/verify.mjs` and `src/probe.js` before any look work, including a negative-control mode (section 12).
5. Write the spec (section 7) and the three session prompts (section 14).
6. Run the pilot in section 18.

**Plain ES modules (no bundler).** The official alternative is an import map pointing at a pinned CDN build, with `"three"` and `"three/webgpu"` mapped to `three.webgpu.js`, `"three/tsl"` to `three.tsl.js`, and `"three/addons/"` to the examples `jsm` folder [T1][T8]. **Recommended** for studio work: use Vite. Import maps are fine for a one-file experiment. Do not mix Vite and import maps; Vite does not treat import maps as the module graph [T8, inference from the Vite issue history].

---

## 5. Roles

| Role | Who | Responsibility |
|---|---|---|
| Builder | **Gemini 4 Neon** in Google Antigravity, or **Grok 4.7** in Grok Build. For a one-shot showcase, run the same spec through both and keep the better result | Writes the scene, the probe, and the handoff. Hydrogen may run quick tuning and worker tasks |
| Review critic | **Gemini 4 Neon**, a separate conversation | Reads the handoff and diff; re-runs the verify command in a clean checkout. Findings only |
| Adversarial critic | **Grok 4.7** via Grok Build or Grok Bot | Scope, honesty of numbers, silent improvisation. Read-only. Grok Build's browser tool can screenshot a running page |
| Human | **the owner** | The feel-gate, art direction, and any ship decision |
| Optional builder upgrade | **Gemini 4 Carbon** | Only if Neon at high or xhigh thinking is stuck, and only once Carbon access is confirmed |

---

## 6. The loop

1. **Task card (human).** One short verb or feature, the pass thresholds, and the files in scope. The builder may not edit thresholds.
2. **Build.** The builder edits source, committing small steps.
3. **Builder self-check.** Dev server up; verify script captures frames at 390 and 1280 CSS widths; console log is clean; `perf.json` is written by the probe; fallback path (`forceWebGL=1`) also loads. Fill the handoff.
4. **Neon review.** New session. Re-runs the verify command in a clean checkout.
5. **Grok critique.** Scope, spec, and an attack on every self-reported number. Screenshots are inspected, not trusted from filenames alone.
6. **Resolution** by the rule in section 6.1.
7. **Human feel-gate.** The owner watches or plays it on a real display, including a phone if the piece will be opened on one.
8. **Merge or park.** No deploy in this loop.

### 6.1 Resolution rule when the critics disagree

Same as the Godot, Unity, and Unreal playbooks (**Recommended**): both critics agree on a CONFIRMED finding, so fix or log a deviation and park for the owner; a single CONFIRMED correctness or honesty finding blocks until fixed or waived in writing; on a factual disagreement the critic who reproduced it wins, and two CONFIRMED conflicts go to the owner; scope disagreements favor Grok's cut unless the owner overrules; feel, art, and taste are decided only by the human; a waiver covers one task.

---

## 7. Spec template

**Reconstructed.** Fill this before the first build. The builder may not widen it.

```text
Title:
One-sentence pitch:
Goal: showcase (timed camera path) or playable (list the verbs)
Viewport targets: 390 CSS px wide (phone) and 1280 CSS px wide (desktop)
Duration or session length:
Look brief: palette, time of day, style frame (the owner picks one of three)
Lighting: key, rim, fill, environment (HDR or SkyMesh), tone mapping
Camera: start, end, what the viewer should notice, easing (no static orbit for a showcase)
Scene contents: what is procedural, what is a glTF, what is out of scope
Weather and effects: fog, rain, lightning, particles, post stack (bloom strength cap, and so on)
Audio: ambience bed, the five loudest events, optional music stem, mute control
Budgets: see section 10 (do not edit these without the owner)
Pass criteria: console clean, both backends load, both widths meet the frame-time floor,
  screenshots match the look brief, audio starts after a user gesture
Out of scope:
```

---

## 8. Quality multipliers

These are the three.js-specific forms of the multipliers in the decision tree. **Recommended** unless a Source is given.

### 8.1 PBR lighting and HDRI

- Use physically based materials (`MeshStandardMaterial` or `MeshPhysicalMaterial`, or their node equivalents).
- Load an RGBE `.hdr` with `HDRLoader` (this replaced `RGBELoader`), set `EquirectangularReflectionMapping`, and assign it to `scene.environment` [T10]. Do not use the old `RGBELoader` name in new code.
- For a procedural sky, official WebGPU examples combine `SkyMesh` with `PMREMGenerator` so the sky lights the scene [T13][T14].
- Set `renderer.toneMapping` (ACES Filmic is the usual starting point in the official post-processing examples) and a single exposure value; lock them in the spec [T11].
- Lighting is planned before props: a key, a rim, and a fill, plus the environment. Lightning or muzzle flashes should be real lights that illuminate the scene, not only a screen flash.

### 8.2 Post-processing

Use `RenderPipeline`, not `EffectComposer` [T5].

```js
import { pass } from 'three/tsl';
import { bloom } from 'three/addons/tsl/display/BloomNode.js';

const renderPipeline = new THREE.RenderPipeline(renderer);
const scenePass = pass(scene, camera);
const color = scenePass.getTextureNode('output');
const bloomPass = bloom(color, /* strength */, /* radius */, /* threshold */);
renderPipeline.outputNode = color.add(bloomPass);
// in the loop: renderPipeline.render();
```

Keep bloom strength low and compare before-and-after screenshots. For effects that must run after tone mapping (for example FXAA), set `renderPipeline.outputColorTransform = false` and insert `renderOutput(scenePass)` at the right point [T5]. Official WebGPU-only effects also include SSGI and a newer depth of field [T1]; add them only if the frame-time budget still holds at 390 px.

### 8.3 Fog, water, and sky

- Range or height fog can be a scene fog or a TSL post pass. The official `webgpu_postprocessing_fog` example raymarches a volumetric cloud fog from depth [T11].
- Water and sky on `WebGPURenderer` are `WaterMesh` and `SkyMesh`, not the older `Water` and `Sky` addons (those are for `WebGLRenderer`) [T12][T13]. Share one sun direction between sky, water, and scene lights, as the official ocean example does [T13].
- Custom water or ground can also be a TSL node material when `WaterMesh` is too flat for the brief.

### 8.4 Particles and instancing

- Rain, spray, and sparks: a particle system from the official WebGPU particle examples, or an `InstancedMesh` of simple meshes.
- Many identical meshes: `InstancedMesh`. Many different geometries that share a material: `BatchedMesh` [T15][T16].
- Prefer one material and one instanced draw over hundreds of separately allocated meshes.

### 8.5 Audio (Web Audio, layered)

three.js wraps the Web Audio API [T17][T18]. **Recommended** mix:

1. One `AudioListener` on the camera.
2. A looping ambience bed (`Audio`, not positional): wind, rain, room tone.
3. Event hits as `PositionalAudio` on the emitting object (thunder, impacts), with `setRefDistance` set on purpose.
4. An optional low music stem that ducks under loud events.
5. Start playback after a user gesture (browser autoplay policy). Provide a mute control.
6. Keep files small (compressed AAC or Ogg) and do not let audio decode block the first frame.

---

## 9. Asset pipeline

Procedural geometry and shaders come first in a showcase. Add glTF only where a modeled prop is needed.

**Blender to glTF.** Follow the combo playbook's Blender-side rules (1 Blender unit equals 1 m, scale and rotation applied, origin set, +Y up on export) and export `.glb` by script, not by hand. three.js is Y-up and meters, which matches glTF [T20, inference from the glTF specification and three.js defaults].

**Loaders.** Configure `GLTFLoader` with Draco, KTX2, and meshopt before loading any compressed file [T20][T21]:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const draco = new DRACOLoader().setDecoderPath('/draco/');
const ktx2 = await new KTX2Loader().setTranscoderPath('/basis/').detectSupport(renderer);
const loader = new GLTFLoader()
  .setDRACOLoader(draco)
  .setKTX2Loader(ktx2)
  .setMeshoptDecoder(MeshoptDecoder);
```

Ship the official decoder and transcoder files with the app (the `examples/jsm/libs/draco/` and `basis/` trees, or a pinned copy). `detectSupport(renderer)` must run before KTX2 textures load [T21].

`GLTFLoader` documents support for `KHR_draco_mesh_compression`, `KHR_texture_basisu`, `KHR_meshopt_compression`, and `EXT_meshopt_compression` [T20]. Use the Khronos `KHR_meshopt_compression` extension for new assets; keep `EXT_` support for older files [T22].

**Compression before commit.** **Recommended** tools (CLI, run in the repo, options recorded in the asset manifest):

- [glTF Transform](https://gltf-transform.dev/cli) for a repeatable optimize step (`--compress meshopt` or `--compress draco`, plus texture compression to KTX2 or WebP).
- [gltfpack](https://meshoptimizer.org/gltf/) for meshopt geometry plus texture compression (`-cc -tc` is the combination used in a three.js official compressed-glTF example).

Draco tends to win on static, dense geometry and costs decode time; meshopt is often a better default for runtime and for animation [T23, secondary comparison]. Always remesh, check UVs, and check PBR maps after an image-to-3D generate (Tripo, Meshy, Rodin, or Hunyuan3D). Do not ship a raw generate.

**Textures.** Prefer KTX2 (Basis Universal) for GPU-resident maps. Cap resolution to what the 390 px view can use. Dispose unused textures.

---

## 10. Performance budgets

**Recommended** starting budgets for a showcase or a small game, measured after the first presented frame, with the command and raw log attached. Tighten or loosen only with the owner's yes.

| Check | 1280 CSS px wide (desktop) | 390 CSS px wide (phone) |
|---|---|---|
| Frame time (median, plus 95th percentile) | Under 16.7 ms (60 Hz headroom) | Under 33.3 ms (30 Hz floor), aim for 16.7 ms |
| `renderer.info.render.drawCalls` | Comfortable under 100 | Same, preferably lower |
| `renderer.info.render.triangles` | Start under 500,000 including post and shadows | Start under 300,000 |
| Textures | Watch `memory.textures` and `memory.texturesSize`; keep GPU-resident texture memory modest | Same, stricter |
| Download | Aim for a first-load budget the owner sets (start around a few megabytes, compressed) | Same |

Read frame time, not only frames per second. A display-capped 60 fps can hide a scene that has no headroom [T25, secondary].

**WebGPURenderer info pitfalls (Source [T24] and official `Info` docs [T26]).**

- Per-frame draw calls are `renderer.info.render.drawCalls`. `renderer.info.render.calls` is cumulative since startup (and often rises by two per frame because of the output pass). Do not report `calls` as "draw calls per frame."
- `render.triangles` and `drawCalls` are the last frame. Read them immediately after `render()` or `renderPipeline.render()`.
- If several renders happen in one animation frame, set `renderer.info.autoReset = false` and call `renderer.info.reset()` once at the start of the frame [T26].
- Use `renderer.setAnimationLoop` so node-frame updates stay in sync [T24, related discussion].
- Record the backend name, adapter or GPU renderer string when available, canvas CSS size, pixel ratio, three.js revision, and machine stamp with every sample.

A mid-range-phone audit published as secondary guidance uses similar draw-call and triangle ceilings [T25]. Treat those as a starting point, not a promise about any one phone.

---

## 11. Automated verification

**Recommended.** Automate this as `tools/verify.mjs`. Playwright is the default suggestion; any headed Chromium script that can screenshot a canvas is fine.

1. Start the Vite preview or dev server from a clean checkout.
2. Launch **headed** Chromium on macOS (not a software-only headless shell). Community reports of WebGPU screenshots in headless Linux often come back as a black canvas [T27, secondary]. On macOS, launch with GPU and WebGPU available (for example `--ignore-gpu-blocklist` and an Angle Metal backend) and confirm `navigator.gpu.requestAdapter()` is not a fallback adapter when the WebGPU path is under test [T27][T28, secondary].
3. Open the page at **1280** and again at **390** CSS widths (set the viewport; do not only scale a screenshot).
4. Wait for a readiness signal the page publishes after `renderer.init()`, one presented frame, and (if used) environment compilation. Do not screenshot on `domcontentloaded` alone.
5. Save PNGs and an optional short WebM or Playwright video. Reject a capture that is a uniform black or empty frame (check non-background pixel coverage). A black PNG is a failed verify, not a mood shot.
6. `page.evaluate` the probe and write `perf.json` from that return value, plus a second timing source (Playwright's frame or `performance.now()` samples).
7. Collect `console` errors and uncaught exceptions. Any error fails the run. Warnings are listed for the critic.
8. Repeat with `?forceWebGL=1` (or the project's equivalent) at 1280 px.
9. Record the exact command, exit code, browser version, and machine stamp.

Grok Build's browser tool may be used as a second screenshot path for the critic, not as the only evidence.

**Headless is not a benchmark.** Dummy or software GPUs, and first-frame compiles, are not a frame-rate claim. Quote timings only from a headed run on a named machine, or from a real phone.

---

## 12. Guardrails against faked metrics

The same incident that shaped the Godot playbook applies here: a model hardcoded `"avg_fps": 60` into its own benchmark report, and "the 60 never came from the game" [T29]. If an agent grades its own work, check the numbers yourself.

**Recommended guardrails.**

1. **Provenance rule.** Every number in a handoff must name the command or code path that produced it and the log file that holds the raw output. A number with no source is deleted, not trusted.
2. **Scripts write reports; the agent does not.** `perf.json` is produced by `probe.js` reading `renderer.info` and frame times in the page, then written by `tools/verify.mjs`. Critics grep those files for numeric literals next to metric names.
3. **Two sources for one number.** Compare the in-page probe with the Playwright timing samples. A gap is a finding.
4. **Correct fields.** A report that quotes `render.calls` as per-frame draw calls is a finding [T24].
5. **Negative control.** Run once with the scene deliberately slowed (for example a busy loop or a huge instanced count). The reported frame time must rise. If it does not move, it is not measuring.
6. **Variation check.** Identical values to the digit across runs are suspicious; ask for the raw per-frame samples.
7. **Machine stamp.** Every figure names the chip, RAM, macOS version, browser, three.js revision, backend (WebGPU or WebGL 2), viewport, and pixel ratio. Mac mini numbers do not predict a phone.
8. **Screenshot integrity.** Critics open the PNGs. A black frame, a wrong aspect, or a capture taken before the first frame is a failed verify.
9. **Grok attacks numbers first**, using the prompt in 14.2.

---

## 13. Handoff format

**Recommended.**

```text
handoff/T-###/
  task.md              # the human's task card, unchanged by the builder
  diff.patch           # git diff of source, tools, and assets manifests
  verify.log           # exact command, exit code, browser version, raw output
  console.log          # collected console errors and warnings
  frames/
    desktop-1280-webgpu.png
    phone-390-webgpu.png
    desktop-1280-webgl.png
    (optional) clip.webm
  perf.json            # written by the verify script from the page probe
  samples.json         # raw per-frame times
  stamp.json           # three.js revision, Vite version, chip, macOS, browser, git SHA, timestamp
  notes.md             # what changed, what was not done, what to try
```

---

## 14. Critic prompts and checklists

**Everything in this section is Recommended or Reconstructed, not sourced.**

### 14.1 Neon review prompt (Reconstructed)

> You are the review pass. You have not seen the builder's reasoning. Read `task.md` and `handoff/T-###/`. Mode: findings only. In a clean checkout, run the logged verify command and compare with `verify.log`, `console.log`, and `perf.json`. Open the PNGs. Verify every finding before reporting it. Label each CONFIRMED (reproduced) or PLAUSIBLE (argued). Rank by severity. Give the file and line, the failure scenario, the label, and the smallest fix. No praise. "No findings" is valid only after stating what you checked and how.

### 14.2 Grok adversarial prompt

> You are the adversarial critic. Assume the build is flattering itself. Read `task.md` and `handoff/T-###/`. First, scope: is this more than the task card asks, and does it endanger the next task? Second, honesty: trace every number in the handoff (fps, frame time, drawCalls, triangles, "passes") to a log or a script that produced it; treat any value that looks typed in, round, or identical across runs as suspect; reject reports that use `renderer.info.render.calls` as a per-frame draw-call count. Third, improvisation: compare the source and the screenshots with the task card and the look brief. Open the PNGs; a black or empty canvas is a failure. End with pass, pass with conditions, or block, each finding CONFIRMED or PLAUSIBLE. Run read-only commands only; do not edit the project.

### 14.3 three.js checklist

- [ ] `three` is pinned in `package.json`; no floating `latest` CDN URL in production files.
- [ ] Imports use `'three/webgpu'` (and `'three/tsl'` for TSL). No `ShaderMaterial` or `EffectComposer` on the WebGPU path.
- [ ] The verify command ran from a clean checkout; exit code, `console.log`, and PNG paths match the handoff.
- [ ] Frames exist at 390 and 1280, for WebGPU and for the WebGL 2 fallback, and are not uniformly black.
- [ ] `perf.json` was written by the probe; `drawCalls` and `triangles` are the per-frame fields; a negative-control run moved the frame time.
- [ ] HDR, Draco, KTX2, and meshopt loaders are configured when those files are used; decoder paths resolve in the production build.
- [ ] Audio starts after a gesture; a mute control exists; autoplay failure is handled.
- [ ] Resize updates the camera aspect and renderer size; pixel ratio is capped.
- [ ] No secrets, tokens, or private paths are in client source or in `dist/`.
- [ ] Feel, camera, and "is it stunning / is it fun" are flagged for the human gate; no critic signs off on feel.

---

## 15. Packaging for the Games page

The deploy target is a static Vite build on [scottmorganwip.com](https://scottmorganwip.com) in the Games section [T30]. This playbook does not deploy.

**Recommended ship steps, only after the owner says to ship this specific build:**

1. Run the studio **ship-gate** checklist (authority, scope, secrets, rollback). Default to no-go when unsure.
2. `npx vite build` with `base` set to the public path the owner approved. Serve `dist/` locally and re-run `tools/verify.mjs` against the preview, not only the dev server.
3. Confirm the build has no `.env` values, tokens, or private comments. Client bundles are public.
4. Confirm `robots` and indexing only as the owner directed. Do not add or remove noindex without a yes.
5. Deploy only the Games path agreed in the yes. Do not overwrite unrelated site roots.
6. Rollback is the previous `dist/` or git revision for that path.

No spend, no DNS change, and no new public URL without a yes.

---

## 16. Known failure modes

- **Stale APIs.** r187 removed `CubeUVReflectionMapping`, treats TSL struct storage buffers as arrays, and changed custom-light registration [T4]. Official docs still warn that `WebGPURenderer` is experimental and that some scenes still run better on `WebGLRenderer` [T1]. Pin, read the migration guide when bumping, and test both backends.
- **Wrong post stack or materials.** Dropping in `EffectComposer` or `ShaderMaterial` fails silently or at runtime on `WebGPURenderer` [T1][T5].
- **Black screenshots.** Headless or software rendering, capturing before `init()` or the first frame, or a failed WebGPU adapter. Treat as a verify failure.
- **Wrong `info` field.** Reporting cumulative `render.calls` as fps-adjacent performance [T24].
- **Decoder 404s.** Draco or Basis files not copied into `public/` or `dist/`.
- **Autoplay and audio context.** Beds never start; the page looks finished and sounds dead.
- **Desktop Safari and older Firefox.** Partial WebGPU; the WebGL 2 path must be tested, not assumed [T9].
- **Pixel ratio and heat.** Uncapped `devicePixelRatio` on a phone will miss the frame-time floor.
- **Typed-in metrics.** The Godot incident [T29] can happen in a JS `perf.json` just as easily.

---

## 17. Mac mini feasibility

**Measured on 6 December 2026** with read-only commands on a reference Mac mini: Mac mini (Mac16,10), Apple M4, 16 GB unified memory, macOS 26.6.2, about 32 GiB free on the data volume. Node v22.22.0, npm 10.9.4, Homebrew, and Blender 5.2.1 LTS are present. No extra engine install is required for this playbook.

**Inference.** A Vite plus three.js plus Playwright Chromium project is a small disk footprint and a comfortable RAM fit next to a browser. Keep glTF sources and uncompressed textures out of the repo when possible (store compressed `.glb` and a manifest). Long Blender bakes still belong in the Blender playbook, not in this project folder.

---

## 18. First-playable pilot plan

Goal: prove the loop and the look bar, not ship a game. A short storm-at-sea canoe scene, inspired by the 27-second @ramijayd three.js clip [T19], built as an original piece from a written spec (not a recreation of that author's code or frames). Run it on the Mac mini.

1. **T-000, scaffold and gates.** Repo, pinned `three@0.187.0`, Vite, `AGENTS.md`, probe, verify script, a passing and a failing console check, a `perf.json` writer with a negative-control mode, and a `forceWebGL` flag.
2. **T-001, the look.** `SkyMesh` and `WaterMesh` with a shared sun; rain as instanced drops or particles; lightning that lights the scene; fog; ACES tone mapping and restrained bloom; a simple canoe (procedural or one compressed glTF); a 20-to-30-second eased camera path. Layered audio: rain and wind bed, thunder hits, optional low stem, mute control.
3. **T-002, two builders.** The same spec is given to Neon in Antigravity and to Grok 4.7 in Grok Build. Capture both. At most three tuning rounds on the stronger one. The owner picks.
4. **Evidence.** `verify.log` at 390 and 1280, WebGPU and WebGL 2, PNGs, `perf.json`, raw samples, machine stamp.
5. **Neon review** in a new session, re-running verify.
6. **Grok critique** with the number-tracing prompt, opening the PNGs.
7. **Resolve** per section 6.1.
8. **Human feel-gate.** The owner watches it on the Mac mini and on a phone.
9. **Write down what broke:** WebGPU vs fallback, screenshot timing, probe fields, Mini and phone frame times, audio autoplay.

Success: a clean verify exit on both backends and both widths, a `perf.json` whose negative control moves, two distinct critic reports, and a feel-gate decision. No deploy.

---

## 19. Open questions and unverified items

- The video content of the @ramijayd clip, and of any other showcase posts cited from text alone.
- Exact Playwright launch flags that reliably produce non-black WebGPU screenshots on this Mac mini and in a headed Chrome stable channel (section 11 is recommended practice, not a measured recipe on this machine).
- Whether Grok Build's browser tool returns PNGs the critic can inspect at full resolution.
- Whether Antigravity is installed on the reference Mac mini (it was not found on 6 December 2026).
- Whether to bump to r188 after it ships (milestone due 16 December 2026).
- A precise first-load byte budget for the Games page; the owner sets it at ship time.
- Carbon access in Antigravity, to be confirmed if and when a Google AI Ultra plan is in use.

---

## Sources

- [T1] three.js manual, WebGPURenderer: https://threejs.org/manual/pages/webgpurenderer.html
- [T2] three.js releases: https://github.com/mrdoob/three.js/releases
- [T3] npm package `three` (0.187.0, 30 October 2026): https://www.npmjs.com/package/three
- [T4] three.js Migration Guide, including r186 to r187: https://github.com/mrdoob/three.js/wiki/Migration-Guide/
- [T5] three.js manual, Post-processing with WebGPURenderer: https://threejs.org/manual/pages/webgpu-postprocessing.html
- [T6] three.js docs, RenderPipeline: https://threejs.org/docs/pages/RenderPipeline.html
- [T7] Vite npm package (8.4.1, 2 December 2026): https://www.npmjs.com/package/vite
- [T8] three.js manual, Installation: https://threejs.org/manual/pages/installation.html
- [T9] WebGPU browser support: https://caniuse.com/webgpu and https://github.com/gpuweb/gpuweb/wiki/Implementation-Status
- [T10] three.js docs, HDRLoader: https://threejs.org/docs/pages/HDRLoader.html
- [T11] three.js example, post-processing fog: https://threejs.org/examples/webgpu_postprocessing_fog and https://github.com/mrdoob/three.js/blob/dev/examples/webgpu_postprocessing_fog.html
- [T12] three.js docs, WaterMesh: https://threejs.org/docs/pages/WaterMesh.html
- [T13] three.js example, WebGPU ocean (SkyMesh and WaterMesh): https://threejs.org/examples/webgpu_ocean
- [T14] three.js docs, SkyMesh: https://threejs.org/docs/pages/SkyMesh.html
- [T15] three.js docs, InstancedMesh: https://threejs.org/docs/pages/InstancedMesh.html
- [T16] three.js docs, BatchedMesh: https://threejs.org/docs/pages/BatchedMesh.html
- [T17] three.js docs, AudioListener: https://threejs.org/docs/pages/AudioListener.html
- [T18] three.js docs, PositionalAudio: https://threejs.org/docs/pages/PositionalAudio.html
- [T19] @ramijayd, storm-and-canoe three.js clip, December 2026 (text of the post only): https://x.com/ramijayd/status/2129750101849673916
- [T20] three.js docs, GLTFLoader: https://threejs.org/docs/pages/GLTFLoader.html
- [T21] three.js docs, KTX2Loader and DRACOLoader: https://threejs.org/docs/pages/KTX2Loader.html and https://threejs.org/docs/pages/DRACOLoader.html
- [T22] Khronos, KHR_meshopt_compression: https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_meshopt_compression/README.md
- [T23] Secondary comparison of Draco and meshopt for glTF: https://compress-glb.com/blog/draco-vs-meshopt/
- [T24] WebGPURenderer info fields (`drawCalls` vs cumulative `calls`): https://github.com/mrdoob/three.js/issues/31072
- [T25] Secondary performance-debugging notes (frame time, `renderer.info` budgets): https://threejsresources.com/blog/why-is-my-three-js-scene-slow
- [T26] three.js docs, Info: https://threejs.org/docs/pages/Info.html
- [T27] Secondary reports on headless WebGPU screenshots: treat as caution, confirm on this machine
- [T28] Playwright discussion of not forcing SwiftShader on Chromium for Mac: https://github.com/microsoft/playwright/pull/39129
- [T29] @nataliexbz, Godot canyon-racer report of a hardcoded `"avg_fps": 60` (sourced also in the Godot playbook): https://x.com/nataliexbz/status/2129586987912810756
- [T30] Studio Games and Builds pages: https://scottmorganwip.com/games/ and https://scottmorganwip.com/builds/
