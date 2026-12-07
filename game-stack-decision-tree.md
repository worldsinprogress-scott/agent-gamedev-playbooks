# Game Stack Decision Tree

Pick the engine, asset pipeline, AI builder and critic, quality techniques, and first pilot for a game before building it.

**Date:** 6 December 2026, America/Chicago
**Status:** Planning reference. Nothing was installed, purchased, pushed to GitHub, or deployed.
**Interactive version:** the Page "Game stack decision tree" (pick answers, get a route). This file is the static copy for the Mini and other bots.
**Builds on:** [README.md](README.md) (playbook index), the three.js, Godot, Unity, Unreal, Blender, and combo playbooks in this folder, and the December 6 tools rundown.

## How to use it

1. Answer the eight gate questions below (or paste the intake prompt at the end into a new chat).
2. Follow the tree to a route. Read that route's card: stack, assets, builder and critic, techniques, risks, pilot.
3. Apply the quality multipliers, which hold on every route.
4. Run the pilot. Only then commit to scope.

## The eight gate questions

1. **Goal:** playable game, or showcase and cinematic?
2. **Where will people see it:** browser link, Mac or PC, phone, console, Roblox?
3. **2D or 3D?**
4. **Visual ambition:** stylized or hand-drawn, or realistic and AAA?
5. **Genre and scope:** action or arcade, puzzle or casual, RPG, sim, or strategy, immersive sim or open world, visual novel or branching text, interactive film or FMV?
6. **Multiplayer:** none, a few players, or large online?
7. **Timeline:** days (jam), weeks, or months?
8. **Hardware:** Mac mini M4 with 16 GB only, or bigger hardware available (external SSD, a PC, or a rented GPU)?

## The tree (first match wins)

```text
1. Showcase + browser link        -> A. Browser code-only showcase (three.js)
2. Showcase, not a live page      -> K. Cinematic showpiece (Blender render)
3. Target is Roblox               -> H. Roblox Studio + MCP
4. Story-first, text and stills   -> I. Visual novel or branching text
5. Interactive film or FMV        -> J. AI clips + thin player
6. Large online                   -> L. Prove the core offline first
7. Console
     realistic + bigger hardware  -> G. Unreal 5.9
     otherwise                    -> F. Unity 6.6
8. Browser
     2D                           -> D. Phaser 4
     3D, systems-heavy, not days  -> C. Babylon.js 9
     3D otherwise                 -> B. three.js game
9. Mobile
     2D                           -> E. Godot 4.7
     3D                           -> F. Unity 6.6
10. Desktop
     2D                           -> E. Godot 4.7
     3D realistic + bigger hw     -> G. Unreal 5.9
     3D realistic, Mini only      -> F. Unity 6.6 (URP)
     3D stylized, immersive sim or months -> F. Unity 6.6
     3D stylized, modest scope    -> E. Godot 4.7
Modifiers: a few players online adds a networking plan inside the route; a days-long timeline
downshifts Unity and Unreal to Godot or a browser stack.
```

## Routes

### A. Browser code-only showcase (one-shot scene)
- **Stack:** three.js r187 with WebGPURenderer and TSL shaders (automatic WebGL 2 fallback), Vite, one static page.
- **Assets:** procedural geometry and shaders first; GLB props from Blender or image-to-3D only where needed.
- **Builder:** Gemini 4 Neon in Antigravity; run the same prompt in Grok 4.7 via Grok Build and keep the better result. Hydrogen for tuning passes.
- **Critic:** Grok 4.7 (its browser tool screenshots the running page), read-only; separate Neon review; the owner makes the feel call.
- **Why:** this is how the viral AI clips are made. No install, no GPU rental, ships as a static page.
- **Techniques:** TSL water or ground shaders; volumetric fog and light shafts with lightning or flame driving scene lights; tone mapping plus restrained bloom, vignette, and grain; eased camera path; layered Web Audio mix.
- **Risks:** WebGPU is full in Chrome and iOS Safari 26 but partial in desktop Safari, so keep the WebGL 2 path; three.js renames APIs often, so pin the version; agent screenshots need a real browser run.
- **Playbook:** [threejs-playbook](threejs-playbook.md) (and the Blender or combo playbooks if a glTF prop is used).
- **Pilot:** 30-second storm-at-sea canoe scene, same prompt in Neon and Grok Build, side-by-side screenshots, at most three tuning rounds.

### B. Browser 3D game (three.js)
- **Stack:** three.js r187 (WebGPURenderer, TSL, node post-processing), Vite, a WASM physics library, Web Audio.
- **Assets:** Blender to GLB with Draco or KTX2; image-to-3D props, remeshed; Grok Imagine for sky, textures, and style frames.
- **Why:** the most impressive solo agent-built games in the earlier top-10 review were browser three.js games. Fast iteration, shareable link, code agents read and test well.
- **Techniques:** baked lighting plus a few real lights; PMREM environment; WebGPU post stack (SSGI, depth of field, bloom) tuned subtly; instancing and LOD; hit-stop, shake, easing; spatial audio.
- **Risks:** download size and phone heat cap realism; no editor, so keep a clear folder layout and a test script; realistic looks cost more in a browser than stylized.
- **Playbook:** [threejs-playbook](threejs-playbook.md), plus the Blender playbook and combo playbook for glTF props.
- **Pilot:** one-room vertical slice, five minutes of play, frame rate logged on the Mini and a phone with the command that measured it.

### C. Browser 3D, systems-heavy (Babylon.js 9)
- **Stack:** Babylon.js 9.0 (26 March 2026: clustered and volumetric lighting, Frame Graph, animation retargeting, WebGPU with WebGL 2 fallback), Inspector, GUI, built-in physics.
- **Why:** more is built in than three.js, which suits RPG, sim, and immersive-sim logic.
- **Runner-up:** three.js for maximum visual control; PlayCanvas v2.18 for a hosted visual editor.
- **Risks:** smaller example pool; same WebGPU and download limits.
- **Pilot:** inventory, dialogue, and one-system slice in one scene.

### D. Browser 2D game (Phaser 4)
- **Stack:** Phaser 4.2.1 (9 July 2026) with Vite.
- **Assets:** Aseprite or Krita; Grok Imagine concept sheets with hand clean-up.
- **Techniques:** pixel-perfect scaling, locked palette, particles, shake, squash and stretch, parallax, short varied audio.
- **Risks:** AI sprite style drift (lock a character sheet); large sprite sheets slow mobile browsers.
- **Pilot:** three-minute arcade loop with one hero, one enemy, and a score screen.

### E. Godot 4.7 (2D, or stylized 3D)
- **Stack:** Godot 4.7 (18 June 2026; macOS universal editor, 158 MB), GDScript. Web export uses the Compatibility renderer, single-threaded by default. C# projects cannot export to the web.
- **Why:** the lightest engine to hand to an agent, comfortable on 16 GB, text-based scenes that diff and test well; desktop, mobile, and web.
- **Techniques:** environment glow and tonemapping early (4.7 adds HDR output); custom shaders; tweens for juice; audio buses with ducking.
- **Risks:** lower realistic-3D ceiling; web 3D is Compatibility only; test output must be real (command plus raw log).
- **Playbook:** godot-playbook and combo-pipelines-playbook.
- **Pilot:** the Godot plus Blender one-room pilot from the playbook index.

### F. Unity 6.6
- **Stack:** Unity 6000.6 (1 September 2026), URP by default; WebGPU for Web builds is production-ready but off until enabled. The reference Mac mini has 6000.6.0f1 installed. Agent route is the Unity CLI and Pipeline package (the in-Editor MCP is deprecated).
- **Why:** best for mobile 3D, console, immersive-sim or systems-heavy games where the ecosystem saves months.
- **Techniques:** URP with baked lighting and probes; Shader Graph; camera work; audio mixer snapshots.
- **Risks:** HDRP is heavy on 16 GB; Editor loops are slower for agents than CLI; console release has its own approvals and kits.
- **Mini fit:** installed (about 18 GB); do not add a second Editor.
- **Rule:** Unity stays off until the owner says Unity.
- **Playbook:** unity-playbook and combo-pipelines-playbook.

### G. Unreal Engine 5.9 (realistic AAA, bigger hardware only)
- **Stack:** Unreal 5.9, currently Preview 2 (final release expected next year per Epic). Mac: 16 GB minimum, 32 GB recommended; Nanite and Virtual Shadow Maps beta on M2 and newer. Unreal MCP drives the editor. Unreal Canvas (image and mesh generation) lists an NVIDIA GPU with 8 GB, outside the Mac setup.
- **Why:** the ceiling for realistic lighting, scale, and cinematic quality; worth the weight only when realism is the point.
- **Risks:** Preview, not final; heavy for a days-long timeline; Mac rendering features are beta or experimental.
- **Mini fit:** does not fit; needs an external SSD or a bigger machine.
- **Playbook:** unreal-playbook.

### H. Roblox
- **Stack:** Roblox Studio with Assistant and the built-in Studio MCP server (generates meshes, materials, and procedural models); Cube 4D generation in beta; Luau.
- **Why:** platform supplies hosting, accounts, and discovery when players and multiplayer are the goal.
- **Risks:** platform rules, moderation, and monetization terms; spend or publishing needs the owner's yes. No playbook yet.

### I. Visual novel or branching text
- **Stack:** Ren'Py, Twine, or a custom web page. (Not re-checked on 6 December; verify at planning time.)
- **Assets:** Grok Imagine backgrounds and character sheets with a locked style; Krita touch-up; music stems.
- **Critic:** Grok 4.7 for continuity and branch logic; the owner owns voice.
- **Risks:** AI art consistency; branch explosion. No playbook yet.
- **Pilot:** a ten-minute branch with three choices that change state and one earlier-choice callback.

### J. Interactive film, FMV, or QTE
- **Stack:** AI video clips (Grok Imagine for video; check other generators at planning time) plus a thin player: HTML video with decision overlays, or Godot's video player.
- **Why:** clip quality and consistency are the product; prove the clips, then build the player.
- **Risks:** continuity drift; Colab GPUs are not guaranteed, units burn until a session is stopped and expire after 90 days; no spend without the owner's yes.
- **Pilot:** three connected clips and two decision points, to test character continuity before more is made.

### K. Cinematic showpiece (rendered video)
- **Stack:** Blender 5.2 LTS (EEVEE with improved screen-space ray tracing for speed, Cycles for final); heavy renders on a Colab GPU if approved.
- **Techniques:** key, rim, and fill planned first; depth of field and volumetrics; color management; sound bed in editing.
- **Playbook:** blender-playbook.
- **Pilot:** ten-second disc-world flythrough, EEVEE draft first, a Cycles test frame second.

### L. Large online: prove the core offline first
- Build the one-minute core loop offline in Godot or a browser stack and test whether it is fun alone. Then Roblox if the audience fits, otherwise Unity with dedicated servers.
- **Risks:** hosting and operating cost (the owner decides); scope growth.

## Quality multipliers (every route)

| Multiplier | What it does | How to ask the agent |
|---|---|---|
| Art direction lock | One style frame, palette, and reference set first | Three style frames, the owner picks one, every asset must match |
| Lighting first | Light and exposure sell the image more than polygon count | Set key, rim, fill, and tone mapping before props |
| Restrained post-processing | Bloom, depth of field, grain, vignette unify the frame | Add each at low strength; compare before and after |
| Custom shaders | Water, fog, toon edges, dissolves give a signature look | Expose three parameters; screenshot at two settings |
| Game feel | Hit-stop, shake, easing, squash make actions land | Give every player action a visual, audio, and timing response |
| Layered audio | Ambience, event hits, and a music stem lift a scene | Specify the bed, the five loudest events, and music behavior |
| Camera craft | Eased, purposeful cameras read as expensive | Describe the path and what the player should notice |
| Performance budget | A smooth frame rate beats extra effects | Set a target; log the command and raw result |
| Vertical slice first | One finished five minutes beats ten half-built systems | Build one slice to final quality, then expand |
| Screenshot in the loop | The builder sees its own output | After each change, run, capture, list three flaws |
| Adversarial critic plus human gate | A second model hunts flaws; the owner decides taste | Read-only critic, findings only; the owner approves each gate |

## Builder and critic roles (verified 6 December 2026)

| Role | Tool | Facts |
|---|---|---|
| Main builder | Gemini 4 Neon in Antigravity | Released 18 Nov 2026; paid Google AI Pro and Ultra in Antigravity and the Gemini app; 1M-token context |
| Fast worker and verifier | Gemini 4 Hydrogen | Released 12 Nov 2026; fast; Antigravity's Orchestrator can switch between Carbon and Hydrogen |
| Escalation | Gemini 4 Carbon | Announced 28 Oct 2026; long-horizon and deep verification; escalate when Neon at high or xhigh gets stuck. Confirm Carbon access if and when a Google AI Ultra plan is in use; do not plan work that requires it until then |
| Second builder and critic | Grok 4.7 in Grok Build | Grok Build 2.0.9 (3 Dec 2026); 256k context (500k long); low to xhigh effort; browser tool can screenshot a running page; Composer 2.5 for quick edits |
| Art and textures | Grok Imagine | Style frames, skies, textures; details not re-checked |
| Human gate | the owner | Feel, taste, art direction |

Loop: build, builder self-check, separate Neon review, Grok critique, resolution rule, the owner's gate. A metric counts only if it names the command and the log that produced it.

## Mac mini fit (M4, 16 GB, about 32 GB free)

| Tool | Need | Verdict |
|---|---|---|
| three.js, Babylon.js, Phaser | Browser and Node | Comfortable |
| Godot 4.7 | 158 MB editor; 4.7 downloads export templates per platform | Comfortable |
| Blender 5.2 LTS | Installed | Fits; offload long renders |
| Unity 6000.6 | Installed, about 18 GB | Fits; no second Editor |
| Unreal 5.9 Preview | 16 GB minimum, 32 GB recommended; about 40 to 60 GB installed | Needs external SSD or bigger machine |
| Colab GPU (optional Google AI Ultra add-on) | 1,000 units a month; G4 about 99 hours, L4 about 500, T4 about 870 | Option; availability is not guaranteed; stop sessions; unused units expire after 90 days; no spend without the owner's yes |

## Procedures and where they fit

| Procedure | Use when | Routes |
|---|---|---|
| Code-only one-shot | The whole thing is code and a browser can show it | A, small B and D |
| Builder plus critic | Anything iterated | All |
| Agent-driven via MCP or CLI | An engine editor must be operated | E, F, G, H, K |
| Blender to engine | Custom assets matter | E, F, G, B, C |
| Engine-first | Systems and scale lead | F, E, G |

## Tools that win in special cases

Re-checked on 6 December: Bevy 0.18 (13 Jan 2026), PlayCanvas v2.18.0 (17 Apr 2026), image-to-3D notes (from tested comparison posts). The rest are from the December 6 rundown; verify before committing.

| Tool | Pick it when | Skip it when |
|---|---|---|
| PlayCanvas | Hosted visual editor for browser 3D with team editing | Code-only agent flow |
| Bevy | Rust and an ECS for a long project | Fast agent loop on 16 GB |
| GameMaker | 2D commercial game with proven console export | Any 3D |
| Defold, Cocos | Small download size on mobile or web | Big 3D |
| MonoGame, LÖVE, Pygame | Tiny code-first prototype | Polish at scale |
| Construct, GDevelop | No-code jam entry in hours | Agent-driven work |
| RPG Maker | Classic JRPG, small crew | Anything unusual |
| O3DE, Stride | A specific need only they meet | Default choice |
| Tripo, Meshy, Rodin, Hunyuan3D | Image-to-3D props: Tripo P2.0 low-poly, Meshy 7.1 textures and rigging, Rodin Gen-2.5 hero detail | Skipping retopology, UV, and PBR checks |
| Aseprite, Krita | Final 2D art and AI sprite clean-up | Never skip; the hand-finishing step |

## Suggested pilot order

1. three.js storm scene (zero install, days). Use [threejs-playbook](threejs-playbook.md).
2. Godot plus Blender one-room pilot (already recommended in the playbook index).
3. Unity, only when the owner says Unity.
4. Unreal, after an external SSD or bigger machine exists.

## Intake prompt for any new game

```text
Plan a new game with me. Answer these before any build:
1. Goal: playable game or showcase?
2. Where will people see it: browser, Mac or PC, phone, console, Roblox?
3. 2D or 3D? Stylized or realistic?
4. Genre and scope: action, puzzle, RPG or sim, immersive sim, visual novel, interactive film?
5. Multiplayer: none, a few players, or large?
6. Timeline: days, weeks, or months?
7. Hardware: Mac mini M4 with 16 GB only, or bigger hardware available?
8. Assets: procedural, Blender, image-to-3D, or hand-drawn?
Then pick a route from the game stack decision tree, name the playbook, list risks, and
propose a one-week pilot with a logged frame-rate check and a screenshot review.
Do not build, spend, or deploy without the owner's yes.
```

## What was checked

Checked on the web on 6 December 2026: Gemini 4 Neon, Hydrogen, and Carbon; Grok 4.7 and Grok Build 2.0.9; Godot 4.7; Unity 6.6; Unreal 5.9 Preview 2 and its Mac requirements; three.js r187; Babylon.js 9; PlayCanvas 2.18; Bevy 0.18; Phaser 4.2.1; Blender 5.2 LTS; WebGPU browser support; Roblox Studio MCP and Cube; image-to-3D comparisons.

Not re-checked: Ren'Py, Twine, GameMaker, Defold, Cocos, Construct, GDevelop, RPG Maker, O3DE, Stride, Grok Imagine details. The claim that the most impressive solo agent-built games were browser three.js games comes from the earlier top-10 review.

Sources:
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- https://aistudio.google.com/docs/choosing-a-model
- https://grok.com/help/models-and-usage/grok-4-7
- https://godotengine.org/releases/4.7/
- https://discussions.unity.com/t/webgpu-out-of-experimental-in-unity-6-6/1734694
- https://forums.unrealengine.com/t/preview-2-unreal-engine-5-9-preview/2852840
- https://dev.epicgames.com/documentation/unreal-engine/macos-development-requirements-for-unreal-engine?lang=en-US
- https://github.com/mrdoob/three.js/releases
- https://blogs.windows.com/windowsdeveloper/2026/03/26/announcing-babylon-js-9-0/
- https://create.roblox.com/docs/studio/mcp
