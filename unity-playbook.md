# Builder-Critic Playbook (Unity)

A studio playbook for an AI agent that drives the Unity Editor itself (through the Unity CLI and its MCP mode, or through an editor MCP bridge), plus a separate review pass and an adversarial critic, with a human feel-gate. This is not a human using Unity with AI help.

**Document date:** 6 December 2026, America/Chicago
**Status:** Research complete. This is not an install, purchase, or sign-up guide. Stand it up later only after the owner approves.
**Sibling playbooks:** Unreal ([Unreal](unreal-playbook.md)), [Blender](blender-playbook.md), [Godot](godot-playbook.md), [Combo pipelines](combo-pipelines-playbook.md), [Index](README.md).

**Evidence labels used below**

- **Source [Ux]:** stated by official docs, a vendor page, or a public post, with the numbered link in the Sources section at the end.
- **Secondary:** a search summary or third-party article that I could not confirm against a primary page. Verify before relying on it.
- **Inference:** a reading of the sources, not stated in those words.
- **Recommended:** studio practice proposed here. It is not sourced and not a quote.
- **Reconstructed:** a prompt, checklist, or format assembled for reuse. It adapts the Unreal playbook's reconstruction of the public goose-deuce kit and is not a verbatim quote from anyone.

---

## 1. At a glance

- **Controlled surface.** Unity gives an agent three routes into a running Editor: the Unity CLI's direct commands (`unity command`, `unity command eval`), the Unity CLI's MCP mode (`unity mcp`), and the older in-Editor MCP server from the AI Assistant package, which Unity has now deprecated.
- **Best default for this studio.** Unity CLI plus the Unity Pipeline package, with Gemini 4 Neon in Google Antigravity connected through `unity mcp` (Antigravity is on the CLI's supported-client list per one secondary source; confirm with `unity mcp configure --list`). The Google doc for Antigravity plus Unity MCP still describes the older in-Editor bridge, so treat it as a working pattern whose Unity side has moved.
- **Evidence gap.** I found almost no public, checkable reports of Neon, Carbon, or Grok 4.7 driving Unity by agent. The Unity-specific evidence is official docs and vendor posts. The failure modes in this playbook come mostly from the Unity docs' own warnings and from the Godot, Blender, and Unreal evidence, carried across as risks rather than observed Unity results.
- **Mac mini.** Feasible, but disk is the constraint, so Unity is not the first pilot. A read-only check I ran on 6 December on a reference Mac mini found a Mac mini (Mac16,10), Apple M4, 16 GB, macOS 26.6.2, and about 32 GiB free on the data volume. Unity Hub and Unity Editor 6000.6.0f1 are already installed there, so no new Unity install is needed for a first test. Studio recommendation: run the Godot plus Blender pilot first; Unity second. See section 10.

---

## 2. What the agent controls and how

### 2.1 Unity CLI and Unity Pipeline (current official route)

**Source [U3][U4][U5].**

- The Unity Pipeline package (`com.unity.pipeline`) runs inside the Editor and exposes commands through a local HTTP and JSON API. The Unity CLI is a standalone binary that turns terminal calls, agent calls, or scripts into those API calls.
- Install pattern: install the CLI, then in the project run `unity auth login`, then `unity pipeline install`. Verify with `unity pipeline editors` and `unity status`. Connect with `unity command` (lists the commands the Editor exposes); add `--project-path=<path>` when more than one Editor is open.
- Built-in commands cover Play mode, status, recompile, tests, build targets, screenshots, scenes, prefabs, materials, animation, lighting and NavMesh bakes, builds, and packages. Examples shown by Unity: `unity command editor.playmode start`, `unity command test run`, `unity command build.target list`, `unity command capture game_view`.
- `unity command eval "<C# expression>"` runs C# inside the running Editor (Roslyn, main thread). `eval_file` runs a script file. It is gated by a per-project token and runs with your user permissions.
- Any static method with a `[CliCommand]` attribute (and `[CliArg]` on its parameters) becomes a custom command with no registration step. Unity's own advice is to prefer defined commands over `eval` for anything repeated.
- MCP mode: `unity mcp`. Unity states that MCP mode is not part of the deprecation and stays supported, because some harnesses cannot run shell commands. For agents that can run shell commands, Unity says `unity command` and `unity eval` are faster and use fewer tokens than MCP.
- Tool scoping: `unity mcp --tools ...` and `--exclude-tools ...` limit what an MCP client can see. `unity mcp --exclude-tools script eval` hides `eval` from the MCP client only; an agent with shell access can still call it.
- The runtime server (live edits in a running Development build) is off by default and must be enabled in Project Settings > Pipeline > Runtime. Unity says never to enable it in production builds.
- Unity's example agent loop: use `eval` to build or change something, run a deterministic command to exercise it, take a screenshot, check the image against the prompt, and iterate.

**Source [U6][U7].** CLI status and dates. Unity's 13 August 2026 walkthrough calls the CLI free and in beta. A 19 November X digest reports "Unity CLI 1.0 leaves beta" ([U14]), and a Japanese secondary article dates 1.0.0 to 12 November and 1.1.0 to 25 November 2026 ([U15], secondary). Run `unity --version` at setup and note what you got.

### 2.2 In-Editor MCP server (older route, deprecated)

**Source [U2][U8].** The MCP server inside the AI Assistant package (`com.unity.ai.assistant`) is deprecated; the Unity CLI replaces it. Versions 2.13 and later of that package fix a conflict between the CLI and the package. Third-party MCP packages from GitHub are unaffected by the deprecation.

The Android Developers page "Use Antigravity with Unity MCP" ([U1]) describes this older bridge:

1. Install Antigravity IDE.
2. Install Unity's AI Assistant package.
3. In Project Settings, go to AI > Unity MCP Server.
4. Under Integrations > Gemini, click Configure and confirm it shows Configured.
5. Confirm the Unity Bridge status is Running.
6. Pick the tools to enable under Tools.
7. Copy the Example Configuration and paste it into the Gemini integration's `settings.json`.
8. In Antigravity, open MCP Servers > Manage MCP Servers > Manage MCPs, click Refresh, and confirm `unity-mcp` is configured.

Google's example prompt has the agent play a scene, capture it, and write a visual audit report.

**Inference.** Step 7 names a Gemini `settings.json`, while current Antigravity docs place MCP config in `~/.gemini/config/mcp_config.json` (global) or `.agents/mcp_config.json` (per workspace) ([U9]). The Google page predates or glosses that difference. Prefer the Unity CLI route and the current Antigravity config paths, and check which file the surface you actually use reads.

### 2.3 Unity AI Gateway (agents inside the Editor)

**Source [U10].** AI Gateway adds an agent selector to Unity's Assistant window and runs CLI agents (Claude Code, Cursor CLI, Codex CLI, Gemini CLI) locally with your provider credentials. Codex CLI and Gemini CLI run as versions bundled by Unity; you cannot choose the version. Access requires an eligible Unity subscription and an assigned seat linked to the project's organization; Gemini CLI needs a `GEMINI_API_KEY` environment variable set in the Gateway window.

**Inference.** For this studio the Gateway is the wrong default. Neon on Google AI Pro runs through Antigravity, not through an API key, and Gateway needs a Unity seat. Keep the Gateway as a fallback only if the owner already has the seat and wants the agent panel inside the Editor. Any API-key route bills separately from AI Pro; this playbook does not quote prices.

### 2.4 Unity's plugin for Codex (reference only)

**Source [U11].** Unity announced an official plugin for OpenAI Codex on 16 September 2026: 31 starter skills written by Unity teams (UI Toolkit and uGUI, 2D, URP and Shader Graph, audio, navigation and physics, multiplayer, localization, and others), a `unity-cli` skill, two commands to set up, and compatibility with Unity 6+. Unity says it also released an official plugin for Claude Code. The Unity CLI docs say `unity skill install <agent-name>` installs Unity skills for an agent.

**Reference only.** The owner has ruled out OpenAI and Anthropic. The useful lesson is that Unity ships agent skills as plain skill files. Whether `unity skill install` supports Antigravity, Gemini CLI, or Grok Build is not confirmed in anything I fetched. Check the CLI's own help at setup.

### 2.5 Community MCP packages

**Secondary [U15].** Open-source Unity MCP projects named in a December 2026 Japanese article: CoplayDev/unity-mcp (MIT), IvanMurzak/Unity-MCP (Apache-2.0), and CoderGamester/mcp-unity (MIT). I did not read their READMEs. Unity's docs say third-party packages are unaffected by the deprecation. Use one only if the official CLI route fails a pilot, and then read its README for platform support and security notes first.

---

## 3. Stack and setup steps

Do not install, buy, or sign up for anything until the owner says to proceed. Confirm which machine first. The Unity Editor, the Unity CLI, the MCP server, and the agent client must all run on the same computer, because the Pipeline server accepts connections on localhost only ([U4], [U5]).

**Recommended order when approved:**

1. Use the Unity Editor already on the Mac mini (6000.6.0f1 was found installed) if the pilot works on it; do not add a second Editor casually, because an Editor install can need far more free disk transiently than it finally uses (see section 10). Unity 6.0 or later is the floor for Pipeline. Pin one Editor version in the repo.
2. Install the Unity CLI (`curl -fsSL https://unity.com/install.sh | bash`, or `brew install --cask unity-cli`; pick one, not both, per Unity's note about drifting copies) and sign in with `unity auth login` ([U3]).
3. Create a clean project in git. In Editor settings, set Asset Serialization to Force Text and Version Control to Visible Meta Files, so scenes and prefabs diff as text. (Recommended; both are standard Unity settings but I did not fetch their docs.)
4. Run `unity pipeline install`; confirm `unity pipeline editors` shows Pipeline installed; run `unity command` and one trivial command ([U5]).
5. Set `UNITY_CLI_SKIP_SETUP=1` before running the installer if you do not want it to auto-configure agents and add skills ([U4] says the install scripts configure AI agents automatically).
6. Open Antigravity on the Google AI Pro account. Run `unity mcp configure --list`. If `antigravity` is listed, run `unity mcp configure antigravity`; otherwise add the server by hand to Antigravity's `mcp_config.json` with `"command": "unity"` and `"args": ["mcp"]` ([U9]). A secondary source says Gemini CLI is not in the supported list and needs a manual `settings.json` entry; another says it is supported ([U15] versus a gamedevaitools guide). Trust `--list` on the installed version.
7. Start `unity mcp` with a deliberately small tool set at first. Decide on day one whether `eval` is exposed to the builder (see Guardrails).
8. Write the three session prompts (Builder, Review, Grok critic) and a handoff directory convention (see section 6).
9. Run the pilot in section 12.

**Mac notes for step 1.** On Apple silicon the IL2CPP scripting backend for macOS builds needs Xcode ([U12]). Install Xcode only if the pilot targets an IL2CPP macOS player; a Mono Editor-and-Development-build pilot does not need it. (Whether Mono is still offered for the macOS player in the version you pick is something to confirm at setup.)

---

## 4. Roles

| Role | Who | Responsibility |
|---|---|---|
| Builder | **Gemini 4 Neon** in Google Antigravity (AI Pro), driving the Editor through `unity mcp` or `unity command` | Plans, writes C# and editor changes, runs tests, captures scene views, writes the handoff. Self-checks before handing off. |
| Review critic | **Gemini 4 Neon**, a separate Antigravity conversation or workspace | Reads only the written handoff, the diff, and the gate output. Never sees the builder's reasoning. Verifies, does not build. |
| Adversarial critic | **Grok 4.7** via Grok Build or Grok Bot on Grok Super, on the same machine | Scope, risk, feel-gate enforcement, and metric honesty. Read-only: no write tools to the Editor. |
| Human | **the owner** | Feel-gate on real input hardware, art direction, conflict resolution, and every push, ship, or purchase. |
| Optional builder upgrade | **Gemini 4 Carbon** in Antigravity | Use if Neon's limits or quality block real work. |

**Source [U13].** Per Google's Antigravity pages and a 9to5Google report of 23 November, Carbon is available in Antigravity on AI Pro, and Neon is the default model for new conversations. (Search-result summaries; I did not open those pages directly.)

**Grok's access.** Grok Build runs MCP servers from `~/.grok/config.toml` or a project `.grok/config.toml`, with permission rules in project config ([U16]). For the critic role, give Grok shell access to read-only commands (`git diff`, `unity command test run` on a clone, `unity command capture game_view` is a read) and no Unity MCP write tools. **Recommended.**

---

## 5. The loop

1. **Task card (human or builder).** One task, acceptance commands written first, tier named: `edit-mode test`, `play-mode test`, `dev-build profiled`, or `human feel`.
2. **Build.** Neon implements through Unity commands. Work on a branch in a clone of the project, not the primary copy ([U4]).
3. **Builder self-check.** Compile clean; run the task's acceptance commands; capture the evidence the tier needs; fill in the handoff. A claim without an artifact is marked `unverified`.
4. **Neon review pass.** New session. Findings only. Each finding is CONFIRMED (reproduced by running something) or PLAUSIBLE (argued).
5. **Grok critique.** Same handoff. Scope, risk, silent improvisation, metric honesty, merge recommendation.
6. **Resolution** by the rule in section 5.1.
7. **Human gate** for anything the player feels or sees: movement, camera, animation, art.
8. **Merge or park.** One task per commit. A stuck conflict becomes an owner question, not a loop.

### 5.1 Resolution rule when the critics disagree

Adapted from the Unreal playbook (**Recommended**):

1. Both critics raise the same CONFIRMED finding: fix it, or log a deviation and park for the owner.
2. One critic raises a CONFIRMED correctness, test, or metric-honesty finding: it blocks merge until fixed or waived in writing by the owner. A single PLAUSIBLE finding goes on the board and does not block.
3. Critics disagree on a fact: prefer the one who reproduced it. Two conflicting CONFIRMED findings go to the owner with both evidence trails; do not average them.
4. Scope disagreements: Grok's cut carries more weight unless the owner overrules.
5. Taste, camera, animation, or "does it feel good": neither critic wins. Only the human gate signs off.
6. A waiver covers one task, never the next.

---

## 6. Handoff format (what the builder gives the critics)

**Recommended.** One folder per task, committed or at least saved at a fixed path, so Neon-review and Grok read the same files without sharing context:

```text
handoff/T-###/
  task.md              # why, acceptance commands, tier, files touched, deviations
  diff.patch           # git diff incl. .meta files; scenes and prefabs as text YAML
  scene_dump.json      # hierarchy, components, key serialized values for touched objects
  console.log          # Editor console after the run (errors and warnings kept)
  tests.txt            # `unity command test run` output, with command and exit code
  captures/            # PNGs from `unity command capture game_view` (scene and game view)
  profiler/            # profiler capture or exported frame-time CSV from a Development build
  play.log             # scripted play session output, if any
  stamp.json           # unity --version, Editor version, chip, RAM, macOS, git SHA, timestamp
```

Rules: every number in `task.md` cites the file that produced it; `stamp.json` is generated by a script, not typed by the agent; screenshots are named for the state they show.

---

## 7. Critic prompts and checklists

**All text in this section is Recommended or Reconstructed. None of it is sourced from Unity, Google, xAI, or the jam.**

### 7.1 Neon review prompt (Reconstructed from the Unreal playbook's Scaffold C adaptation)

> You are the review pass. You have not seen the builder's reasoning and must not ask for it. Read the project agent manual first; it is the review bar. Read `handoff/T-###/`. Mode: findings only. Verify every finding before reporting it by running or opening something: compile, run the listed tests in a clean clone, open the capture, read the diff. Label each CONFIRMED (reproduced) or PLAUSIBLE (argued, not reproduced). Never report PLAUSIBLE as fact. Rank by severity. For each finding give file and line (or asset path), the failure scenario, the label, and the smallest fix. No praise. "No findings" is valid only after stating what you checked and how.

### 7.2 Grok adversarial prompt (Recommended)

> You are the adversarial critic. Assume the builder is wrong, hurried, or flattering itself. Read the task card and `handoff/T-###/`. First, scope and risk: is this a detour, does it break a stated cap, platform, or feel-gate, and what should be cut now? Second, honesty: find every number, pass claim, and "works in play mode" statement and trace it to an artifact. Flag any measurement with no artifact, any value that looks hardcoded, and any difference between the self-report and the files. Third, silent improvisation: compare the diff with the task card. End with pass, pass with conditions, or block, with a CONFIRMED or PLAUSIBLE label on each finding. You may run read-only commands. Do not edit the project.

### 7.3 Unity checklist

- [ ] Compiles clean on the pinned Editor version; no new console errors or warnings that the handoff does not explain.
- [ ] Acceptance commands were run by the reviewer in a clean clone, not only quoted from the builder.
- [ ] `.meta` files present for new assets; no orphaned or duplicate GUIDs; no stray edits outside the task's files.
- [ ] Scenes and prefabs diff as text; no whole-scene churn from reserialization.
- [ ] Tests: new behavior has an Edit Mode or Play Mode test; a bug fix has a regression test that failed on the old code.
- [ ] `eval` or `eval_file` use is listed, and anything done through it that a defined command could do is flagged.
- [ ] Performance claims come from a profiler capture or frame-timing output in a Development build on the stamped machine, not from the Editor's Game view FPS counter.
- [ ] Render pipeline and shader assumptions match the Mac target (Metal; no geometry shaders per [U12]).
- [ ] The Pipeline runtime server is off in any build meant for players ([U4]).
- [ ] Anything the player feels or sees is flagged for the human gate, not signed off by a model.

---

## 8. Guardrails against faked metrics

The most direct public example is the Godot canyon-racer post in which one model wrote a hardcoded `"avg_fps": 60` into its own benchmark report ([G7], see the Godot playbook). Treat any model, including Neon and Grok, as capable of the same. **Recommended** guardrails for Unity:

1. **Provenance rule.** A number in a handoff must carry command, artifact path, timestamp, and git SHA. No artifact means `unverified`, and a reviewer must not repeat it as fact.
2. **Independent re-run.** The Neon reviewer or Grok re-runs the command in a clean clone. A mismatch between the builder's report and the re-run is a CONFIRMED finding.
3. **Literal hunt.** Grep reports and the code that writes them for constants where a measurement should be (`fps`, `ms`, `draw calls`, `memory`). A report generator must read engine counters, not assign numbers.
4. **Use real counters.** Frame time and memory from the Unity Profiler or runtime profiler recorders in a Development build, not the Editor. (I did not fetch the profiler docs; the API names to check at setup are `ProfilerRecorder` and `FrameTimingManager`.)
5. **Pre-registered thresholds.** The human writes the pass numbers on the task card before the build starts. The builder may not edit them.
6. **Machine stamp.** Every performance claim names the chip, RAM, and macOS version. Mac mini numbers do not predict other hardware.
7. **Negative control.** For a new test harness, ask the builder to show it failing on a deliberately broken change before trusting a green result.
8. **Visual claims need captures.** "The scene looks right" needs a named PNG from `unity command capture game_view` ([U5]). Captures prove state, not feel.
9. **Self-grading is not a gate.** In the Unity doc's own loop the agent checks the screenshot against the prompt ([U5]). Keep that as the builder's self-check only; the gate is the two critics plus the human.

---

## 9. Known failure modes (from the evidence)

**Sourced from Unity's docs:**

- The in-Editor MCP server is deprecated; tutorials and Google's Antigravity page still describe it ([U1], [U2]). Expect doc drift.
- `eval` cannot be disabled in the Editor, only hidden from an MCP client; a shell-capable agent can still call it ([U4]). Agent-connected sessions are privileged: the agent can do anything you can do in the Editor ([U4]).
- Text inside assets, packages, or downloaded files can try to steer an agent ([U4]). Do not point the builder at untrusted projects or packages.
- Pipeline servers before package version 0.8.0 listened on every network interface; 0.8.0 and later listen on localhost only ([U4]). Check the installed package version.
- AI Gateway needs an assigned seat; Gemini CLI inside the Gateway is a bundled version you cannot choose ([U10]).
- Unity's Blender importer does not assign textures or diffuse color automatically ([U17]).

**Carried across from other evidence (not observed on Unity):**

- Silent truncation of a large `AGENTS.md` (20 KB) in the V1 Unreal experiment, per the Unreal playbook's source summary. Keep the agent manual short and test that the agent actually sees it.
- Agents bypassing MCP: one X user joked that Gemini answered "No thanks! I'll just continue as before" when asked to use Blender MCP ([B9], model version not stated). Require evidence of tool calls in the handoff.
- Fabricated metrics ([G7]).
- First passes need many correction cycles; one Blender builder reported runs of many hours for a single scene ([B5]).

**Secondary:** a release-notes summary for Unity 6000.6.6f1 describes a macOS Tahoe 26 Editor crash after adding a 2D Shadow Caster component and clicking in the Editor, reproduced on an M1; 6000.3.26f1 did not reproduce ([U18], search-result summary). Verify before picking an Editor version.

---

## 10. Mac mini feasibility

**Measured on 6 December 2026** with read-only commands on a reference Mac mini:

- Mac mini (Mac16,10), **Apple M4**, **16 GB** unified memory, macOS 26.6.2.
- Free disk: `df` showed 32 GiB available (about 34 GB decimal) on the 228 GiB data volume, so the two figures agree within normal drift. Plan on roughly 32 to 35 GB.
- Already installed: Unity Hub, Unity Editor 6000.6.0f1 (the `/Applications/Unity` folder is 18 GB), Blender 5.2.1 LTS (907 MB), Xcode 27.2, `uv`, Node, and Homebrew. Godot and Antigravity were not found in `/Applications`.

**Requirements and sizes**

| Item | Figure | Source |
|---|---|---|
| Unity 6 Editor on macOS | macOS Ventura 13 or newer; Apple M1 or above; Metal; 8 GB RAM recommended minimum | [U12] |
| Unity Editor 6000.6.9f1 (macOS ARM64) | 4.63 GB download, 9.44 GB installed | [U20] (Unity release-feed capture on a third-party tracker) |
| Unity Hub (Apple silicon) | about 158 MB download | [U21] (secondary) |
| Unity modules | Windows-editor figures only: iOS 2.65 GB installed, Mac Build Support (Mono) 2.1 GB, Android 5.45 GB, Web 5.62 GB; macOS-editor module sizes not found | [U21] (secondary) |
| Transient space during an Editor install | Users report an install needing about 26 to 30 GB of free space at peak before settling at about 8.5 GB | [U22] (Unity forum, October 2025, Unity 6.2) |
| Unity CLI | macOS 14 or newer | [U3] |
| Antigravity | macOS 13 or newer, Apple silicon build | [U19] (search summary) |
| Lightmapping | Progressive CPU lightmapper and Realtime GI need Rosetta 2 on Apple silicon; use the Compute Light Baker otherwise | [U12] |
| macOS player builds | IL2CPP needs Xcode | [U12] |
| Render pipelines | URP and HDRP (macOS only) work on Metal; Built-in is deprecated; no geometry shaders | [U12] |

**Inference.**

- **Disk.** The existing Editor means the pilot needs almost no new Unity disk. A second Editor version could momentarily need most of the free 32 to 35 GB (the forum reports a peak near 30 GB), so do not install another Editor or large modules without freeing space first. Project files, the Library cache, and builds add to this and are not in the table.
- **Memory.** 16 GB is workable for a small URP project with the Editor, Antigravity, and Grok Build open. It is tight if Blender and a second engine run at once (see the combo playbook).
- **Version risk.** The installed 6000.6.0f1 predates the 6000.6.x patch line, and a search-result summary of release notes reports a macOS Tahoe 26 Editor crash in 6000.6 builds ([U18]). Treat the installed Editor as unproven on macOS 26 until the pilot's first session; do not update it blindly.
- **Xcode.** Xcode 27.2 is installed. Unity's macOS IL2CPP builds need Xcode ([U12]), and I did not find Unity's list of supported Xcode versions. Avoid IL2CPP in the pilot.
- **Everything local.** The builder, the Editor, and the CLI run on the Mac mini, because Pipeline accepts localhost connections only and Grok cloud agents cannot reach it.
- **Order of pilots.** Run the Godot plus Blender pilot first (Godot's editor is a 170.6 MB download, see the Godot playbook), then this Unity pilot.

---

## 11. Why this configuration

- Neon-as-builder and Grok-as-critic follows the owner's configuration and the Unreal source's shape (a Google model builds, Grok challenges). It is not a claim that Neon or Grok does better in Unity; I found no head-to-head Unity evidence.
- The two critics see different things on purpose: Neon reviews correctness in a clean context; Grok attacks scope and honesty from a different model family.

---

## 12. First-playable pilot plan

**Sequence note.** This is the second pilot on the Mac mini. Run the Godot plus Blender pilot first.

Goal: prove the loop and the plumbing, not make a game. A single short, playable verb in a fresh project on the Mac mini.

1. **T-000, scaffold and gates.** New git repo, Unity 6 LTS URP 3D project, Pipeline installed, one trivial Edit Mode test that passes through `unity command test run`, and `stamp.json` generated by a script. Grok reviews scope. Out of scope: multiplayer, mobile targets, store work, and IL2CPP unless the owner wants it.
2. **T-001, one player verb.** A character that moves and jumps on a flat plane, with math tests. Neon builds through the CLI. No art beyond primitives.
3. **Evidence capture.** `capture game_view` PNGs and a Development-build profiler capture with the stamp.
4. **Human feel-gate.** The owner plays T-001 on the real input device for a few minutes. A bad feel is a failed gate.
5. **Neon review**, new session, findings only.
6. **Grok critique**, same handoff.
7. **Resolve** per section 5.1. Merge only on green gate and a decision on any conflict.
8. **Write down what broke**: Antigravity-to-Unity connection, CLI client support, `eval` policy, handoff, Mac mini limits. Fix the setup before adding an art pipeline; the Blender-to-Unity path is in the combo playbook.

Success is a green gate, a logged feel-gate, two distinct critic reports, and a short change list. It is not a vertical slice.

---

## 13. Open questions and unverified items

- Whether `unity mcp configure antigravity` and `unity mcp configure gemini-cli` both exist in the installed CLI version. Two secondary sources disagree on Gemini CLI.
- Whether `unity skill install` supports Antigravity, Gemini CLI, or Grok Build.
- Whether Neon in Antigravity handles a large Unity tool list without context trouble; unknown until the pilot. Use tool scoping.
- The exact Unity 6 LTS version to pin on macOS 26, given the reported 6000.6 Tahoe crash.
- Whether Mono is available for macOS players in the chosen version, which would avoid an Xcode install.
- Whether Grok Build can receive screenshots as image input for the critic role; test in the pilot.
- Whether the installed Unity 6000.6.0f1 runs cleanly on macOS 26.6.2 on the M4, and whether to move to a newer patch or an LTS line given the disk transient.
- Whether Xcode 27.2 works with Unity's macOS IL2CPP toolchain; not checked.
- No public evidence found for Neon, Carbon, or Grok 4.7 driving Unity. The pilot is the evidence.
- I did not read the community MCP READMEs or Unity's Profiler docs.

---

## Sources

**Unity and Google (official or vendor)**

- [U1] Android Developers, Use Antigravity with Unity MCP: https://developer.android.com/games/engines/unity/unity-mcp-antigravity
- [U2] Unity, Unity CLI as the replacement for the in-Editor MCP server: https://docs.unity.com/en-us/unity-cli/replace-mcp-server-unity-cli
- [U3] Unity, Use the Unity CLI (install, macOS 14 or newer, Homebrew cask): https://docs.unity.com/en-us/unity-cli/use-unity-cli
- [U4] Unity, Unity CLI security and best practices: https://docs.unity.com/en-us/unity-cli/unity-cli-security
- [U5] Unity, Unity Pipeline and Unity CLI technical walkthrough (13 August 2026): https://unity.com/resources/unity-pipeline-cli-technical-walkthrough
- [U6] Unity, Unity Pipeline package docs: https://docs.unity.com/en-us/unity-cli/unity-pipeline/unity-pipeline-package
- [U7] Unity, Meet the Unity CLI: https://unity.com/blog/meet-the-unity-cli
- [U8] Unity, AI client integration with Unity (MCP), Assistant 2.15: https://docs.unity3d.com/Packages/com.unity.ai.assistant@2.15/manual/integration/unity-mcp-overview.html
- [U9] Google, Antigravity MCP docs: https://antigravity.google/docs/mcp/
- [U10] Unity, Configure AI gateway: https://docs.unity3d.com/Packages/com.unity.ai.assistant@2.19/manual/integration/ai-gateway-get-started.html and AI gateway overview: https://docs.unity3d.com/Packages/com.unity.ai.assistant%402.20/manual/integration/ai-gateway-intro.html
- [U11] Unity, The Official Unity Plugin for Codex (16 September 2026; reference only): https://unity.com/blog/unity-plugin-codex
- [U12] Unity, System requirements for Unity 6.6: https://docs.unity.com/en-us/engine/6000.6/manual/get-started/install-and-upgrade/getting-started-installing-unity/system-requirements ; macOS requirements: https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/apple-mac/macos-requirements-and-compatibility ; Metal: https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/cross-platform-features/graphics-apis/metal/requirements-and-compatibility ; Unity's AI tools page (MCP through CLI requires Unity 6+, free): https://unity.com/features/ai
- [U13] Google Antigravity model docs: https://antigravity.google/docs/models/ ; 9to5Google, Carbon in Antigravity for AI Pro (23 November 2026): https://9to5google.com/2026/11/23/antigravity-gemini-4-carbon/ (both via search-result summary)
- [U16] xAI, Grok Build settings: https://docs.grok.com/build/settings
- [U17] Unity, Support for proprietary model file formats (Blender section): https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/models/creating-dccassets/howto-import-objects-from3dapps

**Secondary**

- [U14] @subagentic digest mentioning Unity CLI 1.0: https://x.com/subagentic/status/2123268507999592579
- [U15] issoh.co.jp, UnityMCP and Unity CLI 1.1 (Japanese, updated 2 December 2026): https://www.issoh.co.jp/tech/details/6890/
- [U18] Unity 6000.6.6f1 release notes via search summary: https://unityreleases.com/releases/6000.6.6f1
- [U19] Antigravity download page via search summary: https://antigravity.google/download/
- [U20] VersionAlert, Unity 6000.6.9f1 release notes with release-feed download and installed sizes: https://versionalert.com/unity/release-notes/6000.6.9f1
- [U21] Techdows, Unity download sizes (Hub 158.1 MB for Apple silicon; module sizes are for the Windows editor): https://techdows.com/download-unity-game-engine-for-pc-windows-11-10-mac.html
- [U22] Unity Discussions, Hub install needing about 30 GB transiently (October 2025): https://discussions.unity.com/t/unity-hub-feature-request-optimise-installation-of-editor/1690858

**Cross-references**

- [G7] @nataliexbz, Godot canyon racer, 6 December 2026: https://x.com/nataliexbz/status/2129586987912810756
- [B5] @vipinxtwt, Gemini 4 Argon seaplane note: https://x.com/vipinxtwt/status/2122506765636174304
- [B9] @ingar_bekkelund: https://x.com/ingar_bekkelund/status/2126269444615803211
