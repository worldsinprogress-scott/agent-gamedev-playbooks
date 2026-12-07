# Builder-Critic Playbook (Combined Pipelines: Blender to Unity, Godot, and Unreal)

A studio playbook for AI agents that make assets in one tool and use them in another: Blender builds the asset, and Unity, Godot, or Unreal receives it. It covers the seam between the tools (units, axes, naming, import settings), how a builder and two critics work across two tools, and what a 16 GB Mac mini can run at once.

**Document date:** 6 December 2026, America/Chicago
**Status:** Research complete. This is not an install, purchase, or sign-up guide.
**Read first:** [Blender](blender-playbook.md) and the engine playbook you are targeting: [Godot](godot-playbook.md), [Unity](unity-playbook.md), or Unreal ([Unreal](unreal-playbook.md)). Index: [README](README.md).

**Evidence labels used below**

- **Source [Cx]:** stated by official docs, a repository, or a public post, with the numbered link in the Sources section at the end.
- **Secondary:** a third-party article or search summary I could not confirm against an official page.
- **Inference:** a reading of the sources, not stated in those words.
- **Recommended:** studio practice proposed here. It is not sourced and not a quote.
- **Reconstructed:** a prompt, checklist, or format assembled for reuse. It is not a verbatim quote from anyone.

---

## 1. At a glance

- **One contract, enforced by scripts.** The spec card and an asset manifest fix the units, axes, naming, triangle budget, and export format. Blender writes the stats. The engine side writes an import report from the engine's own data. The critics compare the two files; nobody types a number.
- **Recommended pairings.** Blender to Godot with glTF (`.glb`) first; Blender to Unity with FBX second; Blender to Unreal with FBX third and only on suitable hardware.
- **Units are the classic failure.** The three engines disagree about scale conventions, and each has a documented fix. A calibration asset with known, asymmetric dimensions catches the problem in minutes (section 6).
- **Two builder sessions, not one.** A Blender session and an engine session, each a separate Antigravity conversation, handing off through a folder. This keeps each context small and each critic's job clear.
- **Mac mini.** The Godot plus Blender pair fits comfortably in 16 GB and about 1.1 GB of new disk. Adding Unity is possible but tight on memory. Unreal does not fit the current disk. See section 11.

---

## 2. The seam: what each engine expects

### 2.1 Blender side

- Blender's internal unit is the meter (secondary [C8]; the Blender manual says Unit Scale only changes displayed values, not how things behave internally [C6]); the studio rule (**Recommended**): model at real size with 1 Blender unit equal to 1 m, scale applied (1.0), rotation applied, origin set by the spec, and every asset named by the naming scheme in section 3.
- Export by script, not by hand (`blender --background --python-exit-code 1 --python export.py`; see the Blender playbook). The script records every exporter option it used in the manifest so that the engine side can match it. Unity's guidance says the same thing for the FBX dialog: note each setting so you can match it on import [C1].

### 2.2 Unity (FBX first)

**Source [C1].**

- Unity's "physics and lighting systems expect 1 meter in the game world to be 1 unit in the imported Model file."
- Default file scaling factors: `.fbx`, `.max`, `.jas` = 0.01; `.3ds` = 0.1; `.mb`, `.ma`, `.lxo`, `.dxf`, `.blend`, `.dae` = 1. Where the source application's factor differs, "enabling the Convert Units option" brings the file to Unity scale.
- Preparation: convert NURBS, subdivision surfaces, and the like to polygons; bake deformers before export; put textures in a `Textures` folder in the Unity project; **do not** use Embed Media (it enlarges the project and slows import); keep smoothing groups if you want blend-shape normals.
- Use the latest FBX exporter version your tool supports. Verification step from Unity: sanity-check the file size (for example, larger than 10 KB), then re-import the FBX into the modeling software in a new scene and check it is what you expected.
- Unity can import `.blend` directly by launching Blender in the background, but Unity says not to use proprietary formats in production [C2].
- Unity's Antigravity route is covered in the Unity playbook.

### 2.3 Godot (glTF first)

**Source [C3].**

- Supported: glTF 2.0 (recommended; text `.gltf` or binary `.glb`), `.blend` (calls Blender to export glTF; requires Blender installed), DAE, OBJ (limited: no pivots, skeletons, animations, UV2, PBR), and FBX through the ufbx library.
- `.glb` is the smaller option, with textures inside; `.gltf` plus `.bin` plus textures helps version control because the scene description is text.
- Blend shapes: set Blender's glTF export option Data > Armature > Export Deformation Bones Only to **Enabled**, "otherwise incorrect shading".
- Culling: Blender defaults to backface culling off on materials, so Godot materials get cull mode Disabled; enable Backface Culling on the material in Blender and re-export.
- Direct `.blend` import: needs Blender 3.0 or later (3.5 or later recommended, official release from blender.org); path is set in Editor Settings > Filesystem > Import > Blender > Blender Path; "the `.blend` import process converts to glTF first"; teammates need Blender installed; not available on the Android and web editors.
- Blender versions before 3.2 do not export emissive textures with glTF.
- The glTF exporter's +Y Up default converts Blender's Z-up to glTF's Y-up [C7, secondary summary of the Blender manual].

### 2.4 Unreal (FBX)

**Source [C4][C5].**

- The Unreal FBX pipeline uses FBX 2020.2; a different export version "may result in incompatibilities" [C4].
- FBX Import Options include **Convert Scene** (FBX coordinate system to Unreal's), **Convert Scene Unit** ("from the FBX units of measurement to UE's unit of measure, centimeters"), Import Uniform Scale, and Import Rotation [C5].
- **Secondary** [C8][C9]: Unreal works in centimeters while Blender's unit is the meter. Two clean ways out: set Blender's Scene Unit Scale to 0.01 and model in centimeters, or keep 1.0 and export with Apply Scalings set to FBX All so the header carries the factor; leave the exporter's own Scale field at 1.0. Leaving the defaults is "what puts a scale of 100 on your root bone." From Unreal 5.5, FBX goes through Interchange by default, which renamed some options (for example Import Uniform Scale became Offset Uniform Scale). A 100 times error after import usually means the file's unit tag and contents disagree, and Offset Uniform Scale of 100 or 0.01 is the stopgap [C9].
- **Source (the Unreal playbook).** The V1 experiment's later fix was deterministic Blender checks: a Y-slice vertex test, an FBX `unit_scale=0.01` problem caught in live play, and spatial welds of UV-seam vertices, after four rig rounds had failed.

### 2.5 Summary table

| | Unity | Godot | Unreal |
|---|---|---|---|
| Recommended format from Blender | FBX [C1][C2] | glTF 2.0, `.glb` [C3] | FBX 2020.2 [C4] |
| Scale convention | 1 m equals 1 unit in the imported file; `.fbx` factor 0.01; use Convert Units [C1] | glTF is in meters; not documented in the pages I read, so verify with the calibration asset | Centimeters; Convert Scene Unit [C5] |
| Up axis in the engine | Y up (not checked in sources I read) | Y up for glTF [C7] | Z up (secondary [C9]) |
| Embedded textures | Do not embed in FBX [C1] | Inside `.glb`; or separate with `.gltf` [C3] | FBX import creates materials and textures [C4] |
| Known trap | Embed Media; deformers not baked [C1] | Blend shapes need deformation-bones-only; culling Disabled [C3] | Scale 100 on root; FBX version [C4][C8] |
| Mac mini fit | Installed; tight on 16 GB with Blender open | Best fit | Needs more disk (section 11) |

---

## 3. Naming and manifest

**Recommended.**

- **Names.** `<type>_<name>_<variant>` in lowercase with underscores, for example `prop_crate_wood_a`. No spaces, no non-ASCII. The Blender object, mesh data, material, exported file, and engine asset share the same stem. A script in each engine verifies the stem matches.
- **Manifest** (`asset-manifest.json`, written by the Blender export script, never by hand):

```json
{
  "asset": "prop_crate_wood_a",
  "spec": "spec.md@<git sha>",
  "units": {"blender_unit_scale": 1.0, "meters_per_blender_unit": 1.0},
  "bounds_m": {"x": 1.0, "y": 1.0, "z": 1.0},
  "tris": 0,
  "objects": 0,
  "materials": ["mat_crate_wood"],
  "origin": "bottom_center",
  "exporter": {"format": "glb", "blender": "5.2.1", "options": {"export_apply": false, "export_yup": true}},
  "targets": {"godot": "res://assets/props/prop_crate_wood_a.glb"},
  "tolerance": {"bounds_pct": 1.0, "tris_pct": 0}
}
```

(The numbers above are placeholders; the script fills the real values from the evaluated mesh. The option names are examples to verify against the installed exporter.)

- **Engine import report** (`engine_import_report.json`, written by a script in the engine): the imported asset's bounds converted to meters, triangle count, material count, bone count, clip names and lengths, and the import settings in effect. Compare with the manifest within the pre-registered tolerance.

---

## 4. Roles across two tools

| Role | Who | Across the seam |
|---|---|---|
| Blender builder | **Gemini 4 Neon**, Antigravity conversation A | Builds and exports the asset; owns the manifest. Does not touch the engine project. |
| Engine builder | **Gemini 4 Neon**, Antigravity conversation B | Imports the asset using the manifest; wires it into the scene; writes the import report. Does not edit the asset; sends defects back as a ticket. |
| Review critic | **Gemini 4 Neon**, conversation C | Compares the manifest with the import report; re-runs both scripts. |
| Adversarial critic | **Grok 4.7** via Grok Build or Grok Bot on Grok Super | Hunts for places the two sides agree because they share a typo, a stale file, or a typed number. |
| Human | **the owner** | Art gate on the asset (before it goes into the engine), then the feel-gate in the engine. |

**Why two builder sessions (Inference).** Antigravity conversations carry the whole tool list of each connected MCP server; separate conversations keep Blender's and the engine's tool descriptions out of each other's context, and force the manifest to be the single channel between them. It also gives the critics a natural boundary to attack. If a task is small, one session can do both stages, but the stage gates stay.

---

## 5. The loop

1. **Spec card (human)** for the asset and its use in the engine: dimensions, budgets, naming, formats, thresholds.
2. **Stage A, Blender.** Build, builder self-check, Neon review, Grok critique per the Blender playbook.
3. **Gate A, human art gate** on the contact sheet. No engine work starts before it passes.
4. **Stage B, engine.** Import with the manifest settings; run the engine-side checks; build the scene; write the import report.
5. **Seam review.** Neon (conversation C) compares manifest with report; Grok attacks the seam with the prompt in 7.2.
6. **Resolution** by the usual rule: both critics agree on a CONFIRMED finding, so fix or log a deviation and park for the owner; a single CONFIRMED correctness or honesty finding blocks; on factual disagreement the reproducer wins, two conflicting CONFIRMED findings go to the owner; scope goes to Grok's cut unless the owner overrules; art and feel go only to the human. Waivers cover one task (**Recommended**).
7. **Gate B, human feel-gate** in the engine.
8. **Defect routing.** A seam defect goes to the stage that owns the cause: scale or axis errors go back to Blender's export script; import-setting errors go to the engine side.

---

## 6. Calibration asset and round-trip checks

**Recommended.** These are reconstructed from the Unreal playbook's lessons and the official verification advice, not quoted.

- **Calibration asset.** A solid asymmetric "L" bracket with a stated size in meters (for example 1 m by 2 m by 3 m overall, with a notch that breaks every mirror symmetry) and one named material per face group. Export it through the same script and settings as the real asset, then import it into the target engine. The engine-side script reports bounds in meters and which way each labeled face points. A 100 times or 0.01 times scale error, a swapped axis, a mirrored import, or a lost material shows up immediately, before a real asset is blamed.
- **Round trip.** Re-import the exported FBX or glTF into a fresh Blender scene and render the same contact sheet; Unity recommends re-importing the FBX into the source tool and checking it [C1].
- **Y-slice test.** For rigged assets, slice the mesh at a known height and compare vertex counts between the Blender file and the engine import (the idea comes from the Unreal playbook's V1 fix).
- **Unit tag check.** Read the exported file's unit setting with a script and compare with the manifest (the Unreal playbook's V1 saw `unit_scale=0.01` caught only in live play).
- **Skeleton check.** Bone count, bone names, and one animation clip's length match in Blender and the engine.
- **Material check.** Names match; culling mode matches the spec (Godot defaults to Disabled if the material in Blender had culling off [C3]).

---

## 7. Critic prompts and checklists

**Everything here is Recommended or Reconstructed, not sourced.**

### 7.1 Neon seam-review prompt (Reconstructed)

> You are the seam review. You have not seen either builder's reasoning. Read `spec.md`, `asset-manifest.json`, `engine_import_report.json`, and the handoff folders from both stages. Mode: findings only. Re-run the Blender export script headless and the engine import report script in clean checkouts. Compare bounds, triangle count, materials, origin, and names between the manifest and the report; flag any difference outside the pre-registered tolerance. Verify every finding before reporting it, label it CONFIRMED or PLAUSIBLE, rank by severity, and give the smallest fix and which stage owns it. No praise. "No findings" is valid only after stating what you checked.

### 7.2 Grok adversarial seam prompt

> You are the adversarial critic of a two-tool pipeline. Assume the two builders agree because they share a mistake. Check: (1) does any number in the manifest or the report look typed rather than measured, and which function would have produced it; (2) do the manifest and the report prove the same file (hash or modified time), or could the engine be showing a stale import; (3) did the calibration asset pass in this engine at this settings set, with the real asset's settings identical; (4) is anything in scope that the spec did not ask for. Read-only commands only. End with pass, pass with conditions, or block.

### 7.3 Seam checklist

- [ ] Manifest written by the export script; exporter options listed and match the engine import settings.
- [ ] Calibration asset passed in this engine with identical settings.
- [ ] Bounds in meters within tolerance; triangle count matches; names match.
- [ ] Engine report records a file hash of the imported asset equal to the exported file's hash.
- [ ] Culling, normals, and material names as specified.
- [ ] For Unity FBX: no Embed Media; deformers baked; textures in the project's `Textures` folder [C1].
- [ ] For Godot glTF: deformation-bones-only if blend shapes; backface culling set in Blender [C3].
- [ ] For Unreal FBX: FBX 2020.2; Convert Scene Unit on; Blender unit approach recorded; exporter Scale 1.0 [C4][C5][C8].
- [ ] Rigs: bone and clip checks pass in the engine, not only in Blender.
- [ ] A defect found at the seam is logged against the owning stage.

---

## 8. Guardrails against faked metrics across tools

Same rule as the single-tool playbooks: a number must name the code path that produced it and the log that holds the raw output. Extra points at a seam (**Recommended**):

1. **Different tools measure the same thing; the critic compares.** A bounding box from Blender and one from the engine agreeing within tolerance is real evidence; a manifest that was copied into the report is not. The report script must read the engine's imported asset, not the manifest.
2. **Hash the file at both ends.** Same bytes in, same bytes measured.
3. **Performance claims belong to the engine side only**, from a windowed run with a named machine (see the Godot playbook for why headless is not a benchmark); the Blender side makes triangle and material claims only. The canyon-racer incident (a hardcoded `"avg_fps": 60`) is documented in the Godot playbook [C10].
4. **Negative control.** Change the manifest's expected bounds by 10 percent; the comparison must fail.
5. **Calibration asset before real assets** whenever the exporter, engine, or Blender version changes.

---

## 9. Evidence from real developers

All on X; times America/Chicago; I read post text only and did not watch the attached videos. I did not find a public post that describes a two-critic review across Blender and an engine; the cross-tool critic arrangement in this playbook is a studio design.

- @CarmelitoBauer, 5 December: a 2.5D Godot brawler built "with Gemini models in Antigravity"; "Greybox Blender layout on the left, signed painted overlook room on the right, locked to a 20-degree camera with automated preflight and clipping checks in Godot." The closest public match to the Blender-to-Godot pairing with scripted checks on the engine side. [C11] https://x.com/CarmelitoBauer/status/2129368812982014288
- @proximalcoast, 1 December: "Gemini Neon is a beast. 391 calls. 103M tokens. Godot, Blender." [C12] https://x.com/proximalcoast/status/2127877029446009273
- @Lettrcrafter, 28 November: "Currently using MCP for Blender + Unity to design assets. Neon is doing all of the coding. Just got a asset pipeline done on my local machine last night." [C13] https://x.com/Lettrcrafter/status/2126738298177568958
- @austonion, 4 November: a hackathon workflow "Multiple Images Generated from text -> Meshy MCP > Blender MCP > Unreal MCP." [C14] https://x.com/austonion/status/2118041125114331408
- @jiang96599, 2 December (Chinese, my translation): a multi-agent Godot 4 game for the browser; "66 models across 12 3D battlefields, no external assets imported, all Blender." [C15] https://x.com/jiang96599/status/2128147315169067328
- @nataliexbz, 6 December: lists godot-mcp and blender-mcp as tools "to build games like this with an agent" in a canyon-racer comparison; the text does not say the test runs used them. [C10] https://x.com/nataliexbz/status/2129586987912810756
- The Unreal playbook's V1 and later sources: broken Blender rigs and a deterministic-checks fix (see section 2.4).

---

## 10. Known failure modes

**Sourced**

- Scale: Unity expects 1 unit per meter in the imported file and treats `.fbx` as 0.01 by default [C1]; Unreal converts to centimeters [C5]; a 100 times error is the documented symptom of a mismatched unit tag [C8][C9].
- Unity: Embed Media enlarges the project and slows imports; undeformed rigs need baking [C1].
- Godot: blend shapes and culling [C3]; `.blend` import needs Blender installed on every machine, and unavailable on Android and web editors [C3].
- Unreal: FBX version mismatch [C4]; Interchange option renames since 5.5 make older tutorials hard to follow [C9, secondary].
- Rig failures that burned four rounds in the Unreal playbook's V1 [Unreal playbook].
- Fabricated performance numbers [C10].

**Inference**

- Two builders agreeing on a number that neither measured. Mitigation: file hash and engine-side measurement.
- Stale imports: the engine shows an older version of the asset. Mitigation: hash in the report.
- Memory pressure from two heavy apps open at once on 16 GB (section 11).

---

## 11. Mac mini feasibility

**Measured on 6 December 2026** with read-only commands on a reference Mac mini: Mac mini (Mac16,10), **Apple M4**, **16 GB**, macOS 26.6.2, about 32 GiB free. Installed already: Blender 5.2.1 LTS (907 MB), Unity Hub plus Unity Editor 6000.6.0f1 (`/Applications/Unity` is 18 GB), Xcode 27.2, `uv`, Node, Homebrew. Godot and Antigravity were not found.

| Pair | New disk needed | Memory behavior (Inference) | Verdict |
|---|---|---|---|
| **Godot plus Blender** | Godot editor about 171 MB; export templates 1.3 GB only if exporting [Godot playbook] | Godot's documented recommended editor RAM is 8 GB; Blender is 8 GB minimum, 32 GB recommended; build with `--background` so Blender has no UI, then open Godot | **First pilot.** Fits easily. |
| **Blender plus Unity** | None for the installed Editor; a second Editor install can need about 30 GB transiently [Unity playbook] | Unity Editor plus Blender GUI plus two agent clients is the tight case on 16 GB; run Blender headless | **Second pilot.** Feasible; watch memory and do not install a second Editor. |
| **Blender plus Unreal** | Unreal's installed size is about 40 to 60 GB per a rough estimate (secondary summary: 30 to 40 GB minimal), more than the free disk; 16 GB is Unreal's RAM floor | Unreal Editor alone leaves little headroom on 16 GB | **Not on this Mac mini as configured.** Needs an external SSD or a bigger machine. |

**Working rules for the Mac mini (Recommended).**

- Run the stages one at a time: Blender headless export, then close Blender, then open the engine.
- Keep both agent clients (Antigravity and Grok Build) lean: they are separate processes with their own memory use, which I did not measure.
- Keep exports, renders, and caches inside the pilot repo and delete them after each task; disk is the scarce resource.
- Record `stamp.json` (chip, RAM, macOS, versions) with every performance claim.

---

## 12. First-playable pilot plan (combined)

This is the Godot plus Blender pilot, recommended first on the Mac mini; Unity is second.

1. **P-000, scaffolding.** Both repos (or one repo with two folders), spec card, manifest writer, the engine import-report script, and the calibration asset.
2. **P-001, calibration through Godot.** Blender exports the L bracket as `.glb`; Godot reports bounds and face directions; both critics review. Fix the settings before any real asset.
3. **P-002, one prop.** The Blender playbook's crate goes through stage A and gate A.
4. **P-003, in the engine.** Place it in the Godot pilot scene; produce the import report; seam review by Neon and Grok; resolve.
5. **P-004, human feel-gate.** The owner plays the pilot.
6. **P-005, repeat the calibration asset on Unity** (FBX; Convert Units) once the Unity pilot is under way; compare what changed. Defer Unreal.
7. **Write down what broke**, in particular: unit tags, axes, culling, stale imports, memory behavior on the Mac mini.

Success: the calibration asset reports correct bounds and facing in Godot (and later Unity); the real prop's manifest and import report agree within the pre-registered tolerance with matching file hashes; two critic reports exist; a human decision is logged.

---

## 13. Open questions and unverified items

- Unity's up axis, Blender's FBX exporter option names for Unity, and Godot's stated unit convention are not in the pages I read; the calibration asset exists to settle them empirically.
- The Unreal unit approach (Unit Scale 0.01 versus Apply Scalings FBX All) comes from a third-party guide and an Epic option description; confirm in the Unreal pilot.
- Whether Neon in Antigravity runs two MCP servers (Blender and an engine) in one conversation without trouble; the recommended design avoids needing it.
- Memory use of Antigravity and Grok Build on the Mac mini was not measured.
- The video content of the X posts above.

---

## Sources

- [C1] Unity Manual 6000.6, Preparing your model files for export: https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/models/creating-dccassets/preparing
- [C2] Unity Manual 6000.6, Support for proprietary model file formats: https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/models/creating-dccassets/howto-import-objects-from3dapps
- [C3] Godot docs, Available 3D formats: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html
- [C4] Epic, FBX Content Pipeline (Unreal Engine 5.9): https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-content-pipeline
- [C5] Epic, FBX Import Options Reference (Unreal Engine 5.9): https://dev.epicgames.com/documentation/unreal-engine/fbx-import-options-reference-in-unreal-engine
- [C6] Blender Manual, Scene properties (Unit Scale only influences displayed values): https://docs.blender.org/manual/en/latest/scene_layout/scene/properties.html
- [C7] Blender Manual, glTF 2.0 (via search summary): https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html
- [C8] Cinevva, Blender to Unreal export checklist (secondary): https://app.cinevva.com/guides/blender-to-unreal-export-checklist
- [C9] AssetLoom, Import an FBX character into Unreal Engine 5 (secondary): https://assetloom.io/learn/import-fbx-character-unreal-engine-5
- [C10] @nataliexbz, Godot canyon racer: https://x.com/nataliexbz/status/2129586987912810756
- [C11] @CarmelitoBauer: https://x.com/CarmelitoBauer/status/2129368812982014288
- [C12] @proximalcoast: https://x.com/proximalcoast/status/2127877029446009273
- [C13] @Lettrcrafter: https://x.com/Lettrcrafter/status/2126738298177568958
- [C14] @austonion: https://x.com/austonion/status/2118041125114331408
- [C15] @jiang96599: https://x.com/jiang96599/status/2128147315169067328
- The Unreal playbook: [Unreal](unreal-playbook.md)
