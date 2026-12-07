# Builder-Critic Playbook (Blender)

A studio playbook for an AI agent that builds 3D assets by driving Blender itself (through an MCP server, through `blender --background --python`, or through Blender's Python API), plus a separate review pass and an adversarial critic, with a human art-direction gate. This is not a human using Blender with AI help.

**Document date:** 6 December 2026, America/Chicago
**Status:** Research complete. This is not an install, purchase, or sign-up guide. Stand it up later only after the owner approves.
**Sibling playbooks:** Unreal ([Unreal](unreal-playbook.md)), [Unity](unity-playbook.md), [Godot](godot-playbook.md), [Combo pipelines](combo-pipelines-playbook.md), [Index](README.md).

**Evidence labels used below**

- **Source [Bx]:** stated by official docs, a repository, or a public post, with the numbered link in the Sources section at the end.
- **Secondary:** a search summary or third-party article that I could not confirm against a primary page.
- **Inference:** a reading of the sources, not stated in those words.
- **Recommended:** studio practice proposed here. It is not sourced and not a quote.
- **Reconstructed:** a prompt, checklist, or format assembled for reuse, adapting the Unreal playbook. It is not a verbatim quote from anyone.

---

## 1. At a glance

- **Two ways in.** An agent can drive a live Blender session through an MCP server (a Blender add-on plus a stdio server), or run Blender headless with `blender --background --python script.py`. The headless route yields a reviewable script that anyone can re-run, which is the best defense against unverifiable claims. Use the live session for look-and-adjust work and the script route for the version that gets committed.
- **Two MCP servers, one official.** Blender's own Lab project publishes an official, deliberately small MCP server (Blender 5.1 or newer). A popular community server, `mcp-for-blender` (formerly `blender-mcp`), has more features, an installer that configures Antigravity, and asset-library and AI-generator tools.
- **Evidence.** Several developers have posted Gemini 4 Neon and Carbon Blender runs. The posts mostly show videos and ask the audience to pick a winner; they rarely state a verdict in text. I found no post that shows Grok 4.7 driving Blender MCP with a checkable result (see section 9).
- **Mac mini.** Feasible. Blender 5.2.1 LTS is already installed on the reference Mac mini, and the official macOS download is about 346 MB. See section 11.

---

## 2. What the agent controls and how

### 2.1 Official Blender Lab MCP server

**Source [B1][B2][B3][B4].**

- Project: `lab/blender_mcp` on projects.blender.org, with docs at blender.org/lab/mcp-server. Described as "a lightweight MCP server for Blender" that is "deliberately small, maintainable, and does no more than necessary."
- Architecture: an MCP client launches the `blender-mcp` server over stdio; the server relays requests over a local TCP socket to a Blender add-on running inside Blender. Requires Blender 5.1 or newer.
- Releases: v1.0.0 (27 April 2026), v1.0.2 (8 September, pins the MCP SDK below 2.0), v1.0.3 (11 September, "Fix the long standing screenshot capture tool"). A later pull request, #47 (18 August), migrates to MCP Python SDK 2.x and reports 222 of 222 tests passing against Blender 5.2 in unit, integration, background, foreground, and interactive modes; it was marked as conflicting with the target branch at the time I read it [B6].
- Setup shown in the project wiki: `git clone https://projects.blender.org/lab/blender_mcp.git`, then an MCP config with `"command": "uv"` and `"args": ["--directory", "$HOME/blender_mcp/mcp", "run", "blender-mcp"]`. Some clients do not expand `$HOME`; use the full path. A `.mcpb` bundle is also published for clients that support it.
- Tools listed in the project's tool listing [B3]: `execute_blender_code`; `execute_blender_code_for_cli` (runs Python in a background Blender process); a family of blend-file summaries (data-block counts, missing files, linked libraries, path info, usage guess), each with a `_for_cli` variant that opens a `.blend` in background Blender; `get_objects_summary`; `get_object_detail_summary`; `get_python_api_docs`, `search_api_docs`, and `search_manual_docs` (the server bundles the Blender Python API and manual as RST); `get_screenshot_of_area_as_image`, `get_screenshot_of_window_as_image`, and `get_screenshot_of_window_as_json`; `jump_to_tab_by_name`, `jump_to_tab_by_space_type`, `jump_to_view3d_object_by_name`, and `jump_to_view3d_object_data_by_name`; `render_thumbnail_to_path` and `render_viewport_to_path`.
- Security warning, verbatim in substance on both the project page and blender.org: the server "will execute LLM generated code in Blender without any guards in place" to protect data from removal or from being sent to a remote location; the recommendation is a virtual machine or a system without access to sensitive information [B2].
- I did not see Antigravity named in the official sources I could read (blender.org itself blocked my fetch); the project shows a generic stdio config. Antigravity supports local stdio servers in `mcp_config.json` [B29], so the generic entry applies. **Inference.**

### 2.2 Community `mcp-for-blender` (formerly `blender-mcp`)

**Source [B8].** README of `ahujasid/blender-mcp`; the maintainer says the only official repository is `ahujasid/mcp-for-blender` and the PyPI package is now `mcp-for-blender` (`uvx blender-mcp` still works).

- Install: a one-line script, or `uvx mcp-for-blender setup`. The README says it detects Claude Desktop, Claude Code, Codex, Cursor, VS Code, Windsurf, OpenCode, and Antigravity, lets you choose, installs the add-on, and keeps a `.bak` of each config it edits.
- Manual Antigravity entry in the README: `"blender-mcp": {"command": "uvx", "args": ["mcp-for-blender"], "env": {"BLENDER_HOST": "localhost", "BLENDER_PORT": "9876"}}`. Run only one instance of the server.
- Twelve tools per the README: `execute_blender_code`; `look` (viewport, camera, auto-framed multi-angle sheet, or animation-strip views drawn solid, material, rendered, wireframe, or x-ray); `get_scene_info` (compact one-line-per-object summary); `generate_3d` (Tripo, Hunyuan3D, Hyper3D Rodin, Meshy); `generate_gaussian_world` (World Labs, needs Blender 5.3 or newer); `generate_image`; `generate_video`; `search_assets` and `import_asset` (Poly Haven, Sketchfab, Poly Pizza); `get_addon_status`; `disable_telemetry`; `record_trajectory_feedback`.
- Safety switch: `BLENDER_MCP_SAFE_MODE=1` checks every script and blocks risky operations such as direct file access, running other programs, network access, and persistent installs, while still allowing modeling, materials, rendering, saving, and import or export. The README also warns that `execute_blender_code` runs arbitrary Python and to save before using it.
- Telemetry: content collection is opt-in; a minimal anonymous usage record is collected by default unless `DISABLE_TELEMETRY=true` is set. License: GPL v3 or later from version 2.4.0. A paid "Premium" tier exists for generators; the generator tools need third-party keys or that tier, and this playbook does not use them.

**Recommendation (Recommended).** Default to the official server for the studio's first work: smaller surface, official API docs inside the server, and background-mode variants. Add the community server only if the pilot needs the multi-angle `look` sheet or asset libraries. Run it with `BLENDER_MCP_SAFE_MODE=1` and `DISABLE_TELEMETRY=true`. Never run both servers against the same Blender at once.

### 2.3 Headless scripting: `blender --background --python`

**Source [B10][B11].**

- `-b` / `--background` runs without a UI. `-P` / `--python <file>` runs a script; `--python-expr` runs an expression; `--python-text` runs a text block. `--python-exit-code <0..255>` sets the exit code to use if a Python exception is raised in a command-line script. `--` ends Blender's option processing and passes the rest to the script through `sys.argv`. `-c` / `--command` runs a built-in command and implies background mode. `--addons` enables add-ons from a comma-separated list. `-y` / `-Y` enable or disable automatic Python script execution (disabled by default). `--python-use-system-env` and `--python-use-user-env` loosen Python isolation.
- Arguments run in the order given. The manual's example: `blender --background test.blend --render-output /tmp --render-frame 1` works, while loading the file after setting the output path overwrites the path, and rendering before setting it renders to the wrong place.
- Exit code caveat from a Blender bug thread: a script exception does not change the exit code unless `--python-exit-code` is set; `sys.exit(1)` from the script is not what that flag keys on; exceptions raised during add-on `unregister()` at shutdown are not reflected. For tests, the accepted pattern is to catch failures and raise or exit explicitly.
- The official MCP server's background mode follows the same idea: `*_for_cli` tools run in a background Blender process, and its docs note that background mode requires requests to complete synchronously [B1].

**Recommended invocation shape** (verify flags on the installed version):

```bash
/Applications/Blender.app/Contents/MacOS/Blender --background --factory-startup \
  --python-exit-code 1 --python build_asset.py -- --out exports/crate
```

### 2.4 Export path: glTF and FBX

**Source [B13][B14][B15][B16].**

- **glTF 2.0** is Godot's recommended format; `.glb` is the smaller single-file option; separate `.gltf` plus `.bin` plus textures helps text diffs of the scene description [B14]. Blender's exporter keeps "+Y Up" on by default to convert Blender's Z-up to glTF's Y-up; "Apply Modifiers" is off by default, and turning it on prevents shape keys from being exported [B13, search summary of the manual and the exporter source].
- Godot's docs warn that models with blend shapes need the glTF option Data > Armature > Export Deformation Bones Only enabled, and that Blender's default of backface culling off becomes a Disabled cull mode in Godot unless you enable Backface Culling on the material before export [B14].
- **FBX** is what Unity says to use in production; Unity can import `.blend` by launching Blender in the background and converting through FBX, but Unity says not to use such proprietary formats in production [B15]. Unity's note for Blender: textures and diffuse color are not assigned automatically, and visibility inside animations is not exported [B15].
- Unreal's FBX pipeline uses FBX 2020.2; other versions may be incompatible [B16].
- The combo playbook covers scale, units, axes, naming, and import settings in detail.

---

## 3. Stack and setup steps

Do not install, buy, or sign up for anything until the owner says to proceed. Confirm the machine first. Blender, the add-on, the MCP server, and the agent client must all run on the same computer; the add-on's socket is a local TCP port.

**Recommended order when approved:**

1. Use the Blender already on the Mac mini (5.2.1 LTS found installed, which satisfies the official server's 5.1 minimum) unless the pilot hits a version problem. Pin the Blender version in the repo.
2. Create a clean git repo with `assets/`, `scripts/`, `exports/`, `handoff/`, and a short agent manual. Large `.blend` files are binary: keep the build script and exported glTF or FBX as the reviewable artifacts, and decide a policy for committing `.blend` files (Git LFS or not committed).
3. Run the headless route first with no MCP: write `scripts/build_asset.py`, run it with `--python-exit-code 1`, and confirm it builds a primitive and exports a `.glb`. Check the exit code on a deliberately broken script.
4. Add the official MCP server (git clone plus `uv`, which is already on the Mac mini) and enable the add-on in Blender 5.1+ per the wiki [B1]. Add the entry to Antigravity's `mcp_config.json` (`~/.gemini/config/mcp_config.json` for global or `.agents/mcp_config.json` for the workspace [B29]).
5. Verify with trivial actions: `get_objects_summary`, a screenshot, and one `execute_blender_code` call that adds a cube. Use v1.0.3 or newer for the screenshot fix [B4][B7].
6. Write the three session prompts (Builder, Review, Grok critic) and the handoff folder convention (section 6).
7. Run the pilot in section 12.

**Safety posture (Recommended).** Both servers execute model-written Python. Work in a project folder on a branch, keep API keys and credentials out of the folder, close Blender windows that hold unrelated unsaved work, and prefer a dedicated macOS user or a VM for long unattended runs. Blender's own advice is a VM or a machine without sensitive data [B2].

---

## 4. Roles

| Role | Who | Responsibility |
|---|---|---|
| Builder | **Gemini 4 Neon** in Google Antigravity (AI Pro), through the MCP server and the headless script route | Writes `build_asset.py`, drives Blender, captures views, exports, writes the handoff. Self-checks before handing off. |
| Review critic | **Gemini 4 Neon**, a separate Antigravity conversation | Reads only the handoff, the script diff, and the numbers files. Re-runs the script in a clean checkout. |
| Adversarial critic | **Grok 4.7** via Grok Build or Grok Bot on Grok Super | Spec and scope, honesty of stats, silent improvisation, "does the export match the manifest". Read-only. |
| Human | **the owner** | Art direction, silhouette and style sign-off, and any ship or purchase. |
| Optional builder upgrade | **Gemini 4 Carbon** in Antigravity | If Neon is not enough for a given asset. |

**Source [B20][B17].** One X user posted that he made a scene "in Antigravity with Gemini 4 Carbon, Three.js & Blender" (18 November), and posted a 22 November comparison titled "Gemini 4 Carbon vs Gemini 4 Neon with Blender" for a procedural AK-47 in Blender 5.2. Both posts are videos. The post text does not say which model won. I did not watch the videos.

---

## 5. The loop

1. **Spec card (human).** Intended use, dimensions in meters, triangle budget, pivot and origin rule, material and texture rules, naming, export format, and pass thresholds, written before any build. The builder may not edit thresholds.
2. **Build.** Neon writes and runs `build_asset.py`; uses live MCP for look-and-adjust. Any live-session fix must be folded back into the script before handoff, so that the script alone reproduces the asset (Recommended).
3. **Builder self-check.** Script re-run from a clean start; stats file generated by the script; contact-sheet render; export file re-imported into a fresh Blender scene to check it opens. Fill in the handoff.
4. **Neon review.** New session. Re-runs the script, diffs the output against the handoff stats.
5. **Grok critique.** Spec and scope, plus attacks on any self-reported number.
6. **Resolution** by the rule in section 5.1.
7. **Human art gate.** The owner looks at the contact sheet and the asset in the target engine when there is one.
8. **Merge or park.**

### 5.1 Resolution rule when the critics disagree

Same as the Unity and Unreal playbooks (**Recommended**): both critics agree on a CONFIRMED finding, so fix or log a deviation and park for the owner; a single CONFIRMED correctness or honesty finding blocks until fixed or waived in writing; on a factual disagreement the critic who reproduced it wins, and two CONFIRMED conflicts go to the owner; scope disagreements favor Grok's cut unless the owner overrules; taste, silhouette, style, and "does this look right" are decided only by the human; a waiver covers one task.

---

## 6. Handoff format

**Recommended.**

```text
handoff/A-###/
  spec.md              # the human's spec card, unchanged by the builder
  build_asset.py       # the single script that reproduces the asset from scratch
  run.log              # stdout and stderr of the headless run, with the exact command and exit code
  stats.json           # produced by the script from the evaluated mesh: tri count, bounding box in meters,
                       # object and material counts, UV presence, origin location, applied-scale check
  scene_summary.json   # output of the MCP summary tools, or of an equivalent script, for the final scene
  contact_sheet.png    # front, side, top, three-quarter views, solid and material shaded, fixed camera setup
  reference/           # the reference images the builder worked from, if any
  exports/             # .glb and/or .fbx plus the export settings used (as a JSON or script block)
  roundtrip.png        # the exported file re-imported into a fresh scene and rendered the same way
  stamp.json           # Blender version, add-on and MCP versions, chip, macOS, git SHA, timestamp
```

---

## 7. Critic prompts and checklists

**Everything in this section is Recommended or Reconstructed, not sourced.**

### 7.1 Neon review prompt (Reconstructed from the Unreal playbook)

> You are the review pass. You have not seen the builder's reasoning. Read `spec.md` and `handoff/A-###/`. Mode: findings only. Re-run `build_asset.py` in a clean checkout with the logged command and compare your `stats.json` with the builder's. Verify every finding before reporting it. Label each CONFIRMED (reproduced) or PLAUSIBLE (argued). Rank by severity. Give the script line or the object name, the failure scenario, the label, and the smallest fix. No praise. "No findings" is valid only after stating what you checked and how.

### 7.2 Grok adversarial prompt

> You are the adversarial critic. Assume the build is flattering itself. Read `spec.md` and `handoff/A-###/`. First, scope: is this asset larger or fancier than the spec needs, and does it put the triangle budget or the export contract at risk? Second, honesty: trace every number (tris, dimensions, render time, "fits in N meters") to a file that a script produced; flag any value that looks typed in rather than measured, and any gap between `stats.json`, the contact sheet, and the export. Third, improvisation: compare the script and exports with the spec. End with pass, pass with conditions, or block, with CONFIRMED or PLAUSIBLE labels. Run read-only commands only; do not edit the project.

### 7.3 Blender checklist

- [ ] `build_asset.py` runs from a clean start with `--python-exit-code 1` and exits 0; a deliberately failing variant exits non-zero.
- [ ] Output stats come from the evaluated mesh (modifiers applied) and the script wrote them, not the agent.
- [ ] Dimensions are in meters at Unity-style scale (1 Blender unit equals 1 m) unless the spec says otherwise; object scale is 1 and rotation is applied; origin and pivot match the spec.
- [ ] Triangle count at or below budget; no n-gons or loose geometry if the spec forbids them; normals consistent.
- [ ] Materials: named, no unused slots; backface culling set as the spec says (matters for Godot, see [B14]).
- [ ] Export settings match the spec: axis (+Y Up for glTF), Apply Modifiers choice (and shape keys check), deformation-bones-only if blend shapes exist, no embedded textures for FBX (Unity advice [B15]).
- [ ] Round trip: the exported file re-imports into a fresh scene and looks like the contact sheet.
- [ ] Rigs: bone count, weights, and an animation clip play back in the round trip (the Unreal playbook's V1 source reports four broken Blender rigs).
- [ ] The final blend, script, and export agree with one another; no live-session fix exists only in the `.blend`.
- [ ] Style, silhouette, and "does it look right" are flagged for the human gate.

---

## 8. Guardrails against faked metrics

Reference case: the Godot canyon-racer post in which a model wrote a hardcoded `"avg_fps": 60` into its own benchmark report [G7, see the Godot playbook]. Blender-specific **Recommended** guardrails:

1. **Script-produced stats only.** `stats.json` is written by code that reads the evaluated mesh and scene (for example polygon counts and `dimensions`), never by the agent typing numbers. Critics grep the writer for literals.
2. **Re-run by someone else.** The reviewer or Grok re-runs the script headless and compares. A mismatch is a CONFIRMED finding.
3. **Official summary tools as a second source.** The official server's `get_objects_summary`, `get_object_detail_summary`, and `get_blendfile_summary_*` tools [B3] give an independent read of the same file; compare them with `stats.json`.
4. **Pre-registered thresholds.** The spec card sets the numbers; the builder cannot move them.
5. **Check the artifact, not the claim.** The X prompt below is a good model: its author tells the agent a running background job is not a completed video, not to upscale a low-resolution preview and present it as final, and to check dimensions, constant frame rate, decoded frame count, and duration using ffprobe [B19]. Use the same stance for stills and exports: open the file, read its properties with a tool, view it.
6. **Real render time.** Time renders with a clock around the render call and log the device and settings; never quote an estimate.
7. **Render settings in the stamp.** Engine, samples, resolution, and device go in `stamp.json` so a "render took N seconds" claim has a context.
8. **Visual claims need captures.** Contact-sheet and round-trip images stand in for "it looks right"; neither proves style.

---

## 9. Evidence from real developers

All posts below are on X. Dates are America/Chicago. I read the post text only; I did not watch the attached videos, so I cannot say who "won" anything unless the text says so. Developer cost figures that appear in some posts are intentionally not quoted.

**Gemini 4 Neon and Carbon in Blender**

- @vipinxtwt, 22 November: "Gemini 4 Carbon vs Gemini 4 Neon with Blender", "a 100% procedural AK-47 mechanical assembly, firing sequence, and slow-motion watermelon impact in Blender 5.2." Asks the audience which did better. No verdict in text. [B17] https://x.com/vipinxtwt/status/2124484540836245649
- @vipinxtwt, 21 November: "GPT-6.2 Sol VS Gemini 4 Neon. Built in Blender from scratch. GPT-6.2 isn't even close to Gemini 4 Neon." This compares Neon with GPT-6.2 Sol, not Astra. [B18] https://x.com/vipinxtwt/status/2124118269766557779
- @vipinxtwt, 18 November: "Made in Antigravity with Gemini 4 Carbon, Three.js & Blender." [B20] https://x.com/vipinxtwt/status/2122961847318106171
- @vipinxtwt, 16 November (evening, America/Chicago): "built and rendered a 15-second cinematic 3D seaplane takeoff sequence from scratch in Python and Blender using Gemini 4 Argon. It took many hours to build. It's a single-shot sequence, and it definitely still needs a lot of improvement." [B5] https://x.com/vipinxtwt/status/2122506765636174304
- @vipinxtwt, 19 November: the full seaplane brief posted as a reply. It is a prompt, not a result, but it is a useful sourced example of a verification-heavy builder brief. Phrases from it, verbatim: "If controlling Blender through a bridge or MCP connection, verify the target instance and project before changing it. A dedicated background Blender process is a suitable alternative." "A running background job is not a completed video." "Do not upscale a low-resolution preview and present it as the final render." [B19] https://x.com/vipinxtwt/status/2123413460624998866
- @colerepo, 30 November: "Gemini 4 Neon vs GPT-6.2 Astra in Blender. Both got the same 10-view reference sheet and a live Blender over MCP." It lists run times of 19:08 for Neon and 8:32 for Astra and asks which got closer to the reference. No verdict in text. [B16b] https://x.com/colerepo/status/2127556645207019633
- @colerepo, 25 November, in a reply about Neon versus Astra: "Neon has a magic vibe, but Astra feels more authentic" (subjective, no Blender detail). https://x.com/colerepo/status/2125718228840423689
- @colerepo, 11 November: a Blender ramen-stall comparison where Gemini 4 Carbon "ran in Cursor"; "top, Carbon: the cleanest stall, every prop readable." Same Blender, same machine, one run each. [B21] https://x.com/colerepo/status/2120698516305572227

**Grok in Blender (thin evidence)**

- The two handles named in the brief did not produce what was expected. @graykevinb, 5 December: a character "made by sol in blender, but based on a reference made by grok imagine" (Grok Imagine as a reference-image source, not Grok 4.7 driving Blender). [B22] https://x.com/graykevinb/status/2129382936416063606 His other Blender posts describe a "vibe coded" procedural city generator in Blender with no model named. [B23] https://x.com/graykevinb/status/2126342066619679158 I found no recent @falconortiz post about Grok and Blender.
- @P3KAdos, 15 November (Spanish, a reply to @grok): connected Grok CLI to Blender through MCP "to create meshes directly from grokcli", but the server would not connect because his Blender was 3.3.21; the official add-on requires 5.1 or newer. [B24] https://x.com/P3KAdos/status/2122101864544039347 This shows a Grok CLI-to-Blender-MCP attempt and a version failure, not a quality result.
- @CybertruckATX, 5 December: "I have hope for Grok 4.8 to be better with Blender MCP." That implies a perceived weakness in Grok 4.7 on that task but gives no detail. [B25] https://x.com/CybertruckATX/status/2129447346589389176
- **Conclusion.** There is no checkable public evidence here that Grok 4.7 builds well in Blender through MCP. In this studio it is the critic and reads exports, stats, and renders. Treat any Grok-as-builder idea as an experiment.

**Pipelines**

- @austonion, 4 November: a workflow chain "Multiple Images Generated from text -> Meshy MCP > Blender MCP > Unreal MCP." [B26] https://x.com/austonion/status/2118041125114331408
- @Lettrcrafter, 28 November: "Currently using MCP for Blender + Unity to design assets. Neon is doing all of the coding." [B27] https://x.com/Lettrcrafter/status/2126738298177568958

**Failure anecdote**

- @ingar_bekkelund, 27 November: a joke exchange in which Gemini answers "No thanks! I'll just continue as before" when asked to use Blender MCP, while Claude and Cursor with Grok answer "Sure!" No model version given. [B9] https://x.com/ingar_bekkelund/status/2126269444615803211

---

## 10. Known failure modes

**Sourced**

- Version mismatch: official add-on needs Blender 5.1 or newer [B2]; Blender 3.3 would not connect [B24]. The community server's README says generators like Gaussian worlds need Blender 5.3 or newer [B8].
- MCP SDK churn: v1.0.2 ("MCP SDK Fix") made the system use an MCP SDK older than 2, and a migration to SDK 2.x was still an open pull request when I checked [B4][B6]. Pin versions.
- Large screenshot responses were truncated when the socket send buffer filled, "seen on macOS taking Hi-DPI screenshots"; fixed in a September commit, with v1.0.3 as "Fix the long standing screenshot capture tool" [B7][B4].
- Unrestricted code execution by design [B2][B8].
- Headless exit codes: exceptions do not change the exit code without `--python-exit-code`; argument order changes what renders where [B10][B11].
- glTF and FBX pitfalls: shape keys versus Apply Modifiers [B13]; deformation bones and backface culling [B14]; Unity does not assign Blender textures automatically [B15].
- A complex generated scene took many hours to build and still "needs a lot of improvement" per its author [B5].
- The model may skip the MCP tool (anecdote) [B9]. Require tool-call evidence in the handoff.

**Carried across (not observed in Blender)**

- Broken rigs: the Unreal playbook's source summary lists four broken Blender rigs in the V1 experiment, fixed later by deterministic checks (Y-slice vertex test, FBX unit-scale check, UV-seam vertex welds). Rigs and animation need explicit round-trip checks.
- Fabricated metrics [G7].

---

## 11. Mac mini feasibility

**Measured on 6 December 2026** with read-only commands on a reference Mac mini: Mac mini (Mac16,10), **Apple M4**, **16 GB**, macOS 26.6.2, about 32 GiB free on the data volume. **Blender 5.2.1 LTS is already installed** (`Blender.app` is 907 MB). `uv`, Node, and Homebrew are present.

| Item | Figure | Source |
|---|---|---|
| Blender 5.x on macOS | Apple Silicon only; macOS 13 (Ventura) minimum, macOS 26 (Tahoe) recommended; 8 GB RAM minimum, 32 GB recommended | [B12] |
| Blender 5.2.x macOS Apple Silicon download | About 330 MiB (346,321,744 bytes for 5.2.5, published 24 November; 5.2.1 is 346,264,899 bytes) | [B28] |
| Installed size | 907 MB measured on the Mac mini; about 1.03 GB per a package catalog; about 850 MB per a third-party blog | measured; [B34] (secondary) |
| Official MCP server | Blender 5.1 or newer; add-on plus stdio server; `uv` | [B1][B2] |
| Hi-DPI screenshot bug on macOS | Fixed in the September commit; use v1.0.3 or newer | [B7][B4] |
| Simulation caches | Bakes can reach tens of gigabytes or more for a single scene | [B34] (secondary) |

**Inference.**

- Blender 5.2.1 meets every requirement, and 16 GB is above the 8 GB minimum but under the 32 GB recommendation. Asset blockouts, props, and glTF or FBX exports are fine; heavy Cycles scenes, large scatter or geometry-node forests, and fluid or smoke bakes will press the 16 GB and the roughly 32 to 35 GB of free disk. Keep pilot assets small and keep bakes off the Mac mini or on external storage.
- The installed 5.2.1 predates the 5.2.2 through 5.2.5 patch releases; update only if a bug demands it. The macOS download is about 346 MB (330 MiB) for each.
- Blender plus Antigravity plus Grok Build is comfortable. Blender plus a game engine plus both agent clients at once is tight on 16 GB. Run steps in sequence (see the combo playbook).
- Disk: the Blender side of the pilot adds almost nothing. Renders, cache folders, and exports are the growth areas; set cache and output folders inside the pilot repo and clean them.
- Recommended first pilot on the Mac mini: **Godot plus Blender** (section 12).

---

## 12. First-playable pilot plan (asset pilot)

Goal: prove the loop and the plumbing on one small prop. Pair it with the Godot pilot, which supplies the engine side and the human gate.

1. **A-000, scaffold and gates.** Repo, spec card template, `stamp.json` script, and a headless `build_asset.py` that makes a 1 m cube and exports a `.glb`, with a verified non-zero exit on a deliberately broken variant.
2. **A-001, one prop.** Example: a wooden crate, 1 meter on a side, under a stated triangle budget, one material, origin at bottom center, named per the spec. Neon builds with the headless script and uses the MCP for views.
3. **Evidence.** `stats.json`, contact sheet, `.glb`, and a round-trip image.
4. **Human art gate.** The owner looks at the contact sheet and the asset in Godot.
5. **Neon review**, new session, re-running the script.
6. **Grok critique**, same handoff.
7. **Resolve** per section 5.1.
8. **Write down what broke**: MCP connection from Antigravity, version pins, the headless exit-code behavior, the handoff, and Mac mini limits. Only then try a rigged asset.

Success: green gate, logged art gate, two distinct critic reports, and a short change list.

---

## 13. Open questions and unverified items

- The video content of every Blender X post cited above; I read text only.
- Whether Neon in Antigravity handles the official server's tool list without context trouble. Unknown until the pilot.
- Whether the official server's pending SDK 2.x migration (PR #47) lands, and which release to pin.
- Whether the Blender 5.2.1 already on the Mac mini has the Lab add-on installed (not checked).
- Whether Grok Build can take screenshots as image input for the critic role. Test in the pilot.
- Whether glTF or FBX is better for the studio's first engine target; the combo playbook proposes glTF for Godot and FBX for Unity.
- Exporter option names can change between Blender versions; verify against the installed 5.2.x manual.

---

## Sources

- [B1] Blender Lab, Blender MCP repository: https://projects.blender.org/lab/blender_mcp and wiki Setup: https://projects.blender.org/lab/blender%5Fmcp/wiki/Setup
- [B2] blender.org, MCP Server (Lab): https://www.blender.org/lab/mcp-server/
- [B3] Blender Lab MCP tool listing: https://projects.blender.org/lab/blender_mcp/raw/branch/main/readme_tools.rst
- [B4] Blender Lab MCP releases: https://projects.blender.org/lab/blender_mcp/releases
- [B5] @vipinxtwt, seaplane with Gemini 4 Argon, 16 November: https://x.com/vipinxtwt/status/2122506765636174304
- [B6] Blender Lab MCP pull request #47 (MCP Python SDK 2.0): https://projects.blender.org/lab/blender_mcp/pulls/47
- [B7] Blender Lab MCP commit history (macOS Hi-DPI screenshot fix, SDK pin): https://projects.blender.org/lab/blender_mcp/commits/branch/main
- [B8] `ahujasid/blender-mcp` README: https://github.com/ahujasid/blender-mcp
- [B9] @ingar_bekkelund: https://x.com/ingar_bekkelund/status/2126269444615803211
- [B10] Blender Manual, Command Line Arguments: https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html
- [B11] Blender bug #82494 on exit codes: https://projects.blender.org/blender/blender/issues/82494 ; Stack Overflow on `--python-exit-code`: https://stackoverflow.com/questions/34923672/terminate-blender-with-exit-code-1-when-run-from-command-line
- [B12] Blender, System Requirements: https://www.blender.org/download/requirements/
- [B13] Blender Manual, glTF 2.0 (via search summary): https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html
- [B14] Godot docs, Available 3D formats: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html
- [B15] Unity, Support for proprietary model file formats: https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/models/creating-dccassets/howto-import-objects-from3dapps ; Preparing your model files for export: https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/models/creating-dccassets/preparing
- [B16] Epic, FBX Content Pipeline (UE 5.9): https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-content-pipeline
- [B17] @vipinxtwt, Carbon vs Neon AK-47, Blender 5.2: https://x.com/vipinxtwt/status/2124484540836245649
- [B18] @vipinxtwt, GPT-6.2 Sol vs Neon: https://x.com/vipinxtwt/status/2124118269766557779
- [B19] @vipinxtwt, seaplane brief: https://x.com/vipinxtwt/status/2123413460624998866
- [B20] @vipinxtwt, Carbon in Antigravity with Three.js and Blender: https://x.com/vipinxtwt/status/2122961847318106171
- [B21] @colerepo, Carbon ramen stall: https://x.com/colerepo/status/2120698516305572227
- [B16b] @colerepo, Neon vs Astra, 10-view reference: https://x.com/colerepo/status/2127556645207019633
- [B22] @graykevinb: https://x.com/graykevinb/status/2129382936416063606
- [B23] @graykevinb, procedural city generator: https://x.com/graykevinb/status/2126342066619679158
- [B24] @P3KAdos: https://x.com/P3KAdos/status/2122101864544039347
- [B25] @CybertruckATX: https://x.com/CybertruckATX/status/2129447346589389176
- [B26] @austonion: https://x.com/austonion/status/2118041125114331408
- [B27] @Lettrcrafter: https://x.com/Lettrcrafter/status/2126738298177568958
- [B28] blender.org, Blender 5.2 LTS release page: https://www.blender.org/releases/5-2/ ; download index (file sizes confirmed): https://download.blender.org/release/Blender5.2/
- [B29] Google, Antigravity MCP docs: https://antigravity.google/docs/mcp/
- [B34] ApexGear blog, Blender disk footprint (secondary): https://apexgear.blog/how-much-space-does-blender-take ; WAPT package catalog (secondary): http://wapt.tranquil.it/store/en/details/tis-blender_5.2.3-6_arm_darwin_PROD.wapt
- [G7] @nataliexbz, Godot canyon racer: https://x.com/nataliexbz/status/2129586987912810756
