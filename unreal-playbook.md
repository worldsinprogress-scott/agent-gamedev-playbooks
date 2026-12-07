# Builder-Critic Playbook (Unreal Engine)

A studio playbook for a builder model that drives Unreal Editor through MCP, plus a separate review pass and an adversarial critic, with a human feel-gate.

**Document date:** 6 December 2026, America/Chicago  
**Status:** Research complete. Not an install, purchase, or account sign-up guide. Stand it up later only after the owner approves.

**Evidence labels used below**

- **Source:** stated by the original author, the jam pages, or official docs, with a link or citation.
- **Inference:** a reading of those sources, not stated in those words.
- **Reconstructed:** a prompt, checklist, or handoff format assembled for reuse. It is not a verbatim quote from the jam.

---

## Source summary

**What they built.** Auston LeRoy (`@austonion`, itch publisher SnoobieJunes) entered *Under the Mountain: Director's Cut* in Epic's 2026 AI MegaJam, Solo Driver plus Glass Box, Unreal Engine track. The player is an obsidian dragon under a mountain. Health is tied to a gold hoard. Thieves steal gold and sap health; the player flies out to scare or kill them, which raises infamy and brings soldiers. The loop is designed as a five-minute volcanic cavern and valley raid. The theme "Director's Cut" is literal: L1 or Tab smash-cuts the fight into slow-motion, letterboxed cinema. Controls ship for a PS5 DualSense and for keyboard and mouse. Platforms on the itch page are Windows 10/11 and macOS (Apple Silicon).

**Timeline (America/Chicago).**

- 27 October–4 November 2026: Experiment V1, an open-world dragon sim on Meta Wonder models and Unreal Engine 5.8. Source (Glass Box site and the 13 November X note): 145 commits, 132 open-world tasks, silent 20 KB `AGENTS.md` context truncation, four broken Blender rigs, shipped 42 minutes late, flight felt awful on a controller. The same pages also state a 2.23 billion token figure for V1; that is published usage telemetry, not a dollar cost.
- 11 November 2026, 1:00 PM CT: official kickoff and theme reveal (11:00 AM PT).
- 11 November 2026, 11:00 PM CT: jam start (12:00 AM EST on 12 November).
- 12 November 2026: clean-room `git init` for Experiment V2. No V1 code or art carried over, declared under Official Rules §7(h).
- 12–13 November: Hour-1 DualSense flight gate passed on the first live playtest; hero dragon and Day 1 title showcase shipped. Public Day 1 posts went up on 13 November at 4:18 AM CT.
- 15 November 2026, 7:59 PM CT: official submission deadline (5:59 PM PT). A full Mac `.app` package is logged on 14 November; final pre-submission audit and itch pack are logged on 15 November.
- 15 November, 9:07 PM CT: itch page posted, with later X and LinkedIn notes. Winners are due by 29 January 2027. As of 6 December 2026, voting was still in progress and no placement had been announced.

**Outcome (source).** A playable packaged game was submitted, with both a Windows zip and a Mac arm64 zip. The author wrote on X, "Not quite what I wanted; but still absolutely amazing considering I started from scratch 3 days ago." On LinkedIn he called it "60% to a full game." In a 16 November reply he said he had tried to narrow scope at the start and still "didn't get half of it done." Cut features included eating (and goats), sleeping, a good-or-bad dragon choice, multiple human factions, and a denser RPG valley. The itch page lists the game as "In development." A Games & AI Seattle talk, "Unreal 5.9: Agentic 3D Dragon Game," is scheduled for 8 December 2026, 8:00–11:00 PM CT (6:00–9:00 PM PT).

**Key links.**

- Day 1 post: https://x.com/austonion/status/2121185875958595990
- Day 1 Glass Box note (the long write-up): https://x.com/austonion/status/2121185879687614679
- Public Glass Box log: https://snoobiejunes.github.io/gamejam/
- itch game page: https://snoobiejunes.itch.io/under-the-mountain
- Jam rating page: https://itch.io/jam/2026-epic-ai-megajam/rate/5351374
- Official jam page: https://itch.io/jam/2026-epic-ai-megajam
- Day 3 YouTube recap: https://www.youtube.com/watch?v=irywBpu73t4
- Post-jam process kit (created 21 November 2026, announced 24 November 9:16 PM CT): https://github.com/SnoobieJunes/goose-deuce
- Author site: https://www.auston.org

The game repository is private (stated on the Glass Box site). The itch page claims "full prompt history" lives on the Glass Box site; the public page is a task-by-task telemetry log, not a dump of prompts.

---

## Roles

The source is a solo human plus several models, not a two-model pair. The earlier shorthand "Carbon built, Grok criticized" is true for Day 1 scope and the flight gate, and incomplete for the rest of the jam.

### Builder (source)

**Stated.** The V2 stack line is "Gemini 4 Carbon + Grok 4.7 (adversarial Devil's Advocate) + Claude Opus + UE 5.9 (106+ MCP toolsets)." The Day 1 X post says he is "using Gemini Carbon over Muse." The itch AI disclosure lists Gemini 4 Carbon, Gemini 4 Hydrogen, Claude Opus 5.5, Grok 4.7, and Meituan LongCat 2.5.

**What each model actually did (from the Glass Box task log).**

- **Gemini 4 Carbon** was the early builder, 12–13 November: clean-room scaffold (T-000), hero dragon asset and rig (T-001), arcade flight math and pawn (T-002), shoulder and chest welds (T-012, T-013). After T-013, Carbon disappears from the logged builder column.
- **Gemini 4 Hydrogen** became the main mid-to-late builder from 13 November onward: arena and Fab dressing, cinema camera and HUD, most PIE and packaged work, `vision_analyze` captures, Mac packaging, and the itch storefront pack. On 17 November he told Tim Sweeney that "Gemini 4 Hydrogen was able to use meshy, blender and unreal MCPs." On 19 November he wrote that Hydrogen "was astounding" and that he could not attribute everything to the model because the stack was still evolving.
- **Claude Opus 5.5** ran isolated worktrees for C++ and offline layout (T-014 combat and ground math; T-016 terrain bake and spawn markers), then merged with Hydrogen, who did the Unreal MCP, Niagara, and PIE proof.
- **Grok 4.7** was not only a critic. It also authored isolated-worktree math and C++ (T-006 raider and notoriety math; T-017 landing flare draft) and later implemented credits, audio sliders, and ground-strafe aim (T-033, T-034, SFX pack, T-027) when the owner had locked the machine against PIE.
- **Meituan LongCat 2.5** appears once, as a subagent on the final pre-submission audit (T-055).

**Inference.** Carbon was the planned flagship builder. Hydrogen took over most editor-driving work after Day 1. "Builder" in this source is a role that moved between models, not a single locked model.

### Critic (source)

**Stated.** Grok 4.7 is named "adversarial Devil's Advocate" in the V2 stack. On T-000: "Grok 4.7 adversarial pass killed Web/Wasm boondoggle (<500 MB / 2 GB cap) and enforced the Hour-1 DualSense flight gate." The same task's model line is "Gemini 4 Carbon + Grok 4.7 (wow scope/risk audit)."

**What that means, from the log.** The one clearly labeled adversarial audit is a scope and risk pass at scaffold time: it stopped an experimental web package path and made the first-hour controller feel-gate a hard requirement. Later Grok work is implementation or a C++ draft in a worktree, not labeled as critique.

**Not stated.** The critic prompt itself, the exact wiring (API, chat, Hermes `delegate_task`, or otherwise), and what the tag "wow" means.

### Human (source)

The author was not a passenger. Source examples:

- **Co-direction of art.** He co-directed the Iron-Hoard Obsidian Dragon (coal-sheen scales, armor of melted swords, crowns, and coins).
- **Feel-gate.** V1 tuned flight from headless CSVs and failed on a controller. V2 required a live PS5 DualSense sign-off in Hour 1 and passed on the first playtest. The owner's line, quoted in the log: "STUPENDOUS... flight feels so fluid and animations are crisp."
- **Visual bug catching.** Owner video and screenshots found the shoulder split during flap, the chest scissor tear, a front-chest skinning pull, and 8K mip blur. Agents then fixed those bugs.
- **Hard stops.** On some tasks the owner "locked the screen" or "locked the machine and ordered no PIE/screenshots," so Grok shipped headless tests only and left feel to a later owner playtest.
- **Scope and taste.** He narrowed the pitch to a five-minute loop, still cut a large share of the remaining vision, and kept writing the storefront prose himself (T-045: "preserving owner tagline prose").
- **Submission.** A human has to submit, per jam rules. He also handled the Windows-build problem from a five-year-old Mac (renting a virtual Windows machine, a friend testing the build).

**Inference.** The human's distinctive job is not typing the C++. It is art direction, a hardware feel-gate, catching what screenshots and video show that tests miss, and stopping the agents when the machine or the design is not ready.

---

## Tooling and stack

### Engine and project

- Unreal Engine **5.9.0-preview-1** (Day 1 note). itch and the Glass Box site say Unreal Engine 5.9.
- `bUseUnity=false` (this is Unreal's combined-translation-unit flag, for MSVC-safe incremental compiles, not the Unity engine).
- Coverage with **llvm-cov**. Floor started at 50 percent, later ratcheted to 65 percent. Measured figures in the log range from about 68 percent to 81.4 percent.
- Packaging scripts: `Scripts/gate.sh`, `Scripts/package.sh`, `Scripts/board-check.sh`, `Scripts/test-fast.sh`.
- Targets: Win64 and Mac gates from T-000. He developed on a five-year-old Mac and shipped both a Mac `.app` and a Win64 zip. Official jam rules accept Windows, macOS, Android, or iOS packages; the experimental web target requires the 5.9 MegaJam Preview and size caps that Grok rejected.

### MCP servers and toolsets (source)

- Unreal MCP with **All Toolsets**, `TargetAllowList=["Editor"]` on MCP and AllToolsets. That matches Epic's 5.9 Preview 1 workaround: new projects can leave toolset plugins off, so an agent sees no editor tools until All Toolsets is enabled or that `.uproject` line is added.
- "106+ MCP toolsets," including **FabToolset** and **PCGToolset**. Later tasks also name SceneCaptureToolset, MaterialEditingLibrary, GeometryScript, Landscape, and Niagara.
- Day 1 stack line also says "4 meta-tool MCP." **Inference, not confirmed:** four MCP servers in the harness (for example Unreal, Meshy, Blender, and one more), as distinct from 106+ Unreal toolsets. The fourth server is not named.
- Official Unreal MCP (Epic, 5.9): Experimental. Server binds to `http://127.0.0.1:8000/mcp` by default, loopback only, no authentication, Streamable HTTP and SSE only (no stdio, no WebSocket). Tool calls run one at a time on the game thread. Docs: [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor).

### Agent harness (source vs official alternative)

- **Source harness: Hermes Agent** (Nous Research). Stated on itch, in a 15 November X reply, and in the earlier Meta hackathon stack ("Hermes is the vehicle"). He pointed people to the [Hermes Meshy plugin](https://hermes-agent.nousresearch.com/marketplace/meshy) and Meshy's [meshy-unreal skill](https://github.com/meshy-dev/meshy-cookbook/blob/af61f67dd058bc16b5d89d9768b750cbff564b40/skills/meshy-unreal/SKILL.md). Isolated worktrees (`utm-wt-t006`, `utm-wt-t014`) and later a `delegate_task` overlay in the public kit are consistent with Hermes, but the jam log does not spell out the invoke path.
- **Official Google path, not used in the source:** [Antigravity with Unreal MCP](https://developer.android.com/games/engines/unreal/unreal-mcp-antigravity), from Unreal 5.8 on. Enable Unreal MCP and All Toolsets, auto-start the server, then in Antigravity add:

```json
{
  "mcpServers": {
    "unreal-mcp": {
      "serverUrl": "http://127.0.0.1:[YOUR_PORT]/mcp"
    }
  }
}
```

### Other tools (source, itch disclosure)

- **Art:** Meshy AI (meshy-7.1, plus image models named nano-banana-pro and gpt-image-2-5-flare), FAL image generation, Blender 5.2, Fab sourced packs (StyleHex rocks, a stylized stone wall, Birch Biome Sample; later some unused Fab packs were trimmed).
- **Sound:** FAL ElevenLabs sound-effects path; score by Keith Vernon-Hutchinson / Hutchinson Music (four licensed tracks, all rights reserved).
- **Vision QA:** a `vision_analyze` step on PIE and packaged captures, plus ffmpeg frame inspection on some Blender or animation tasks.
- **Process files in the private repo:** `TASKS.md`, `docs/PLAN.md`, `PRE-JAM-DECLARATION.md`, `goose-deuce.md`, `Scripts/gate.sh`.
- **Model effort settings:** not stated. The tag "wow" on some Grok lines is unexplained.

### Jam rules that shaped the setup (official itch page and secondary quotations of the Official Rules)

- Dates: 12–15 November 2026. Theme: Director's Cut. Solo or up to five humans; no limit on agents. AI is optional.
- §7(h), as quoted by contemporary guides citing the Official Rules PDF: entrants may prepare AI tools, agent configurations, MCP settings, prompt libraries, and scripts before the contest period; all other game content (gameplay, levels, and art other than listed sourced assets) must be created during the contest period. Epic may ask for those materials or their version-control history. This playbook did not retrieve the Official Rules PDF itself; treat that wording as secondhand until the PDF is in hand.
- Glass Box is a prize modifier for the best dev log, submitted with the game. Solo Driver is a prize modifier for the best solo game.
- A human, not an agent, must submit.

---

## Loop and workflow

### The cycle, as run during the jam (source)

1. **Clean-room scaffold and gates first** (T-000). New git repo, editor-only MCP toolsets, coverage gate, Win64 and Mac packaging gates. Critic audit of scope and risk before content work.
2. **Hour-1 human feel-gate on real hardware.** Flight had to feel good on a PS5 DualSense before the rest of the game was allowed to grow. V1's lesson: headless metrics are not a feel-gate.
3. **One board of tasks** (`TASKS.md`), with IDs (`T-000` … `T-055` in the public log). Cadence sweeps (T-011, T-032) audit the board, raise the coverage floor, and seed or defer work.
4. **Implement, then prove at a stated tier.** Tiers in the log include `unit`, `PIE`, and `packaged+human`. A task is not green on a self-report. Proof is tests (`gate.sh`, llvm-cov), live Play-In-Editor, `vision_analyze` on captures, a Mac `.app` boot, or an owner playtest.
5. **Parallel worktrees for some lanes.** Opus or Grok authored math and C++ in an isolated worktree; Hydrogen wired actors, MCP, and PIE on the main line; then a merge (one log line calls it a "QB merge") after a clean compile.
6. **Owner screenshots, video, and locks.** Visual bugs came from the human; some sessions were forbidden to open PIE.
7. **Package early, then keep packaging.** A failsafe Mac `.app` is logged on 14 November (T-035), with a Win64 transfer archive staged, before the 15 November deadline.
8. **Deviations are written down.** `goose-deuce.md` is already a live file during the jam (swept in T-011 and T-032). The public [goose-deuce](https://github.com/SnoobieJunes/goose-deuce) kit, created 21 November 2026, is a later extraction, not proof that every public template line ran during the jam.

### Ten-step loop (reconstructed from the post-jam kit)

The public `AGENTS-TEMPLATE.md` states this loop. Label it **reconstructed / post-jam kit**, not jam-verbatim:

1. PICK — first eligible `[ ]` task in `## Now` whose dependencies are done and whose `Gated:` is `none`.
2. CLAIM — mark `[~]` DOING (claimer and date). In a multi-agent repo, commit the claim on the shared trunk first.
3. PLAN — restate acceptance criteria, files, and tests in the session output. If the plan is wrong or ambiguous, stop and escalate.
4. IMPLEMENT — smallest complete change. Out-of-scope breakage becomes a new task, unless it blocks this one.
5. TEST — fast suite while iterating; full gate before commit. Never end an iteration red.
6. DOCUMENT — README, changelog, plan, and agent manual in the same iteration.
7. RECONCILE — if anything departed from the written task, the step-3 plan, the plan doc, or the standards, log it in `goose-deuce.md` in this commit.
8. REVIEW — stage only the task's files, then re-read the staged diff as a hostile reviewer.
9. COMMIT — run the Definition of Done; one task, one commit.
10. NEXT — pick the next eligible item, or end the session cleanly.

### Handoff format between builder and critic (reconstructed)

The jam log does not publish a handoff template. The following is reconstructed from the worktree pattern and the public kit's task format:

```text
Task: T-### — <title>
Why: <one line>
Accept: <runnable commands, plus any PIE / packaged / owner-feel checks>
Touches: <paths>
Depends: <ids or none>
Gated: none | owner | hardware

Builder report:
- Plan (files and tests)
- What changed
- Tests: <command> → <result>   [proven on <platform> | inferred]
- Visual proof: <capture path or none>
- Deviations: none | goose-deuce.md <date> "<title>"
- Open questions for the critic and the owner

Critic report:
- Findings, ranked, each with file:line (or task-level scope note)
- Label: CONFIRMED (reproduced) or PLAUSIBLE (argued, not reproduced)
- Smallest fix or recommended cut
- Gate recommendation: pass | pass with conditions | block
```

For a parallel worktree lane, add the worktree name (the source used forms like `utm-wt-t006`), a compile-clean merge note, and who will run the PIE proof (in the source, that was usually Hydrogen).

### Critic prompt and checklist (reconstructed)

No jam critic prompt was published. Two layers are useful, and both are reconstructed.

**Layer A — scope and risk (what Grok is stated to have done on T-000).** A Devil's Advocate pass on the plan, before content ramps up:

- Is this task or target a detour that will blow a package cap, a platform limit, or the remaining calendar?
- Is the first human feel-gate on real hardware scheduled early enough, and is it a hard gate?
- What should be cut now so the playable loop can ship?

**Layer B — review session (from the public kit, `prompts-template.md` Scaffold C, abbreviated).** This is the post-jam wording, lightly tightened, not a jam quote:

> Review the working-tree or staged diff. Read the project agent manual first; its standards are the review bar. Mode: findings only, or fix as one finding equals one task equals one commit. Verify every finding before reporting it. Label each CONFIRMED (reproduced) or PLAUSIBLE (argued, not reproduced). Never report PLAUSIBLE as fact. Report findings ranked by severity, each with file:line, the failure scenario, the label, and the smallest fix. No praise, no padding. "No findings" is valid only after stating what was checked and how.

**Checklist (reconstructed from observed gates and the kit).**

- [ ] Scope: no new packaging target, platform, or feature that breaks stated caps or the feel-gate.
- [ ] Acceptance commands were named and, for CONFIRMED items, run.
- [ ] Full test gate green, coverage at or above the floor.
- [ ] New behavior has tests; a bug fix has a regression test that failed on the old code.
- [ ] Staged diff is limited to the task's files; no stray edits.
- [ ] Hostile reread: wrong logic, missed call sites, broken invariants, untested paths, comments that claim unexercised behavior.
- [ ] Proven vs inferred is labeled; no self-reported "it works in PIE" without a capture or owner playtest when the task's tier requires one.
- [ ] Deviations logged, or "Deviations: none" is true.
- [ ] Cross-platform gates still hold if the project ships more than one package.
- [ ] Feel and art: if the change is player-facing, it is flagged for the human feel-gate rather than signed off by a model.

### Gates (source)

| Gate | Who signs it | When |
|---|---|---|
| `gate.sh` / unit tests / llvm-cov floor | Agent, then recorded in the task log | Every product task |
| Live PIE proof | Builder, often with `vision_analyze` | Most content and gameplay tasks |
| Owner DualSense (or other hardware) feel | Human | Hour 1, and after player-facing control changes |
| Owner screenshot or video | Human finds, agent fixes | When the picture disagrees with the tests |
| Packaged boot (Mac `.app`, later Win64) | Agent plus human playtest | From the first failsafe package through submission |
| Owner machine lock | Human | When PIE or captures are not allowed |

---

## What worked, what failed, and lessons

### What worked (source)

- A hard Hour-1 feel-gate on a real DualSense produced flight the owner accepted on the first live playtest, after V1 had rewritten flight three times from headless data and still failed.
- Deterministic Blender checks (a Y-slice vertex test, FBX `unit_scale=0.01` caught in live PIE, spatial welds of UV-seam vertices) stopped rig failures that had burned four V1 rounds.
- Narrowing to a five-minute cavern and valley loop, plus a literal theme mechanic, produced a submitable game in three days from a clean repo.
- Parallel worktrees let one model write tested math or C++ while another drove the editor, then merged cleanly (T-006, T-014, T-017).
- Coverage as a ratchet (50 percent, then 65 percent) and a green `gate.sh` gave a repeatable Definition of Done.
- `vision_analyze` on PIE and packaged frames caught HUD, collision, shader, and title-screen issues tests did not.
- Packaging a Mac `.app` a day early, with a Win64 transfer staged, left time for a final audit.
- Writing deviations and board state into the repo (`goose-deuce.md`, cadence sweeps) is the author's own later explanation for why silent improvisation is the failure mode, not improvisation itself.
- Free Fab dressing plus a few Meshy hero assets was enough to get a 213-actor arena into PIE quickly (T-004).

### What failed or stayed rough (source)

- V1: bloated open-world scope, context truncation of `AGENTS.md`, broken rigs, late ship, failed feel.
- V2 still did not reach half of the already-narrowed vision (author). Eating, sleeping, factions, and a denser valley did not ship. The submitted game was "rough" (author, 17 November) and "60% to a full game" (LinkedIn).
- Web/Wasm was considered and rejected as a "boondoggle" against package caps. Epic's 5.9 Preview 1 notes also record that premade Mac and Linux builds were missing part of the Wasm support files, which is independent confirmation that web was a fragile path on Mac.
- Some late tasks could not open PIE because the owner had locked the machine; feel had to wait.
- Windows packaging from a five-year-old Mac was a late stress point. Official rules already allowed a macOS package; he still wanted Win64 and looked at a rented virtual machine and a friend's PC. Both zips eventually shipped.
- Thieves clipping, floating, and stalling on the hoard were still being fixed in the final pre-submission audit (T-055).
- Experiment V3 (Carbon plus Kaigen3D private beta, planned about two weeks after 12 November) was not found in the public posts retrieved through 5 December 2026.

### Lessons worth keeping

1. Gate feel on the controller (or the real input device) early, not on headless metrics.
2. Scope the playable loop first; treat package-target detours as critic fodder.
3. Keep the critic in a separate pass so it can kill work the builder is already invested in.
4. Prove work at a named tier (unit, editor, packaged, human). Label proven vs inferred.
5. Let the human own art direction and feel; use owner video as a first-class bug report.
6. Log departures from the plan in the same commit. Do not let the model silently change the design.
7. Package before the last day.
8. The editor MCP server lives on the machine that is running the editor. Remote or cloud agents cannot drive it unless they are actually running on that machine. Official Unreal MCP is loopback-only and has no authentication; do not expose it to the network.

---

## Adapting it for a small studio

This section is studio planning, not a claim that the source used this exact layout. The source used Hermes, Carbon then Hydrogen as builders, Grok as Devil's Advocate and sometimes as a second implementer, and Claude Opus 5.5 in isolated C++ worktrees. The owner has ruled Anthropic out, so the Opus lane is not part of the studio configuration below.

### Primary configuration

| Role | Primary studio choice | Notes |
|---|---|---|
| Builder | **Gemini 4 Neon**, driving Unreal Editor through Unreal MCP, inside **Antigravity**, on **Google AI Pro** | Official Antigravity + Unreal MCP path. Neon is the default builder for this studio, including first pilots. |
| Review critic | **Gemini 4 Neon**, in a **separate Antigravity conversation or workspace** from the builder | Same model family, fresh context. It must not see the builder's chain of thought, only the written handoff, the diff, and the gate output. |
| Adversarial critic | **Grok 4.7**, on **Grok Super** (Grok Bot, Grok Build, or a local session; not a cloud agent against a loopback MCP port on another machine) | Devil's Advocate: scope, risk, feel-gate enforcement, and cross-model challenge. |
| Human | the owner | Feel-gate, art direction, conflict resolution, and any push, ship, or purchase. |
| Optional builder upgrade | **Gemini 4 Carbon** | This is the source's original early builder, and Carbon remains available in Antigravity on higher Google tiers. Use it if Neon limits or quality block real work, not as the default. |

Hydrogen was the source's main mid-to-late builder. It is not required in the primary studio configuration. If a Google tier in front of the owner actually exposes Hydrogen in Antigravity, treat it as an extra builder option, not as a substitute for the Neon review pass or for Grok.

### How the two critics divide the work

Run them in this order after the builder's handoff, unless the change is plan-only (then Grok may go first).

**Neon review pass (close-range, same-family, new session).** Ask it to behave like Scaffold C: findings on the staged diff and gate output.

- Correctness of the change as written: logic, missed call sites, invariants, untested paths.
- Comment and doc honesty: no claim that tests did not exercise.
- Editor and asset consistency: Blueprint or C++ wiring, material and Niagara setup, packaging flags, MCP-touched actors that tests cannot see.
- Visual or capture checks when the task tier is PIE or packaged, if captures are in the handoff.
- Merge quality: is this one task, one commit, and in blast radius?

It should not re-open the product pitch or invent a new feature set. Its job is "is this change true, complete, and safe to merge?"

**Grok 4.7 adversarial pass (cross-model Devil's Advocate).** Ask it to challenge the plan and the risk, then to read the same handoff.

- Scope and calendar: is this a Web/Wasm-style detour, a package-cap problem, or work that should be deferred?
- Feel-gate: does player-facing movement, camera, or combat still require a human session on real hardware before it can be called done?
- Silent improvisation: did the builder depart from the written task without a deviations entry?
- Architecture and test honesty, as a second model that does not share Neon's habits.
- A pass / pass-with-conditions / block recommendation, with CONFIRMED vs PLAUSIBLE labels.

Grok should not drive Unreal MCP in this configuration unless the owner later adds a parallel implementer lane. The primary critic job is audit, not a second builder.

### How conflicts between the two critics are resolved

The human has the final word, especially on feel, art, and scope. Critics do not vote the human down, and they do not deadlock the board.

1. **If both critics agree** on a CONFIRMED finding, the builder must fix it or log a deviation and park the task for the owner. Do not merge a jointly blocked change.
2. **If only one critic raises a finding,** keep the CONFIRMED / PLAUSIBLE label. A single CONFIRMED correctness or test-gate finding is enough to block merge until it is fixed or the owner waives it in writing. A single PLAUSIBLE finding is filed on the board; it does not block unless the owner says it does.
3. **If the critics disagree, classify the disagreement before anyone "wins":**
   - **Correctness, tests, or packaging brokenness.** Prefer the critic who reproduced the finding (CONFIRMED over PLAUSIBLE). If both are CONFIRMED and still conflict, stop and show both evidence trails to the owner. Do not average them.
   - **Scope (should this exist at all).** Give Grok heavier weight, because that is the job it actually performed in the source (killing the Web/Wasm path, forcing the Hour-1 feel-gate). Neon review may argue that a cut leaves the change incomplete; that is useful, but it does not override a scope cut the owner accepts.
   - **Taste, camera, animation, or "does this feel good?"** Neither critic wins. The human feel-gate is the only sign-off.
4. **Write the conflict down** as a short owner question: both findings, both labels, both recommended fixes, and the smallest decision that unblocks the board. Then continue with the next eligible task. A stuck review is a park, not a loop.
5. **Approval is instance-by-instance.** A waiver on T-017 is not a waiver on T-018.

### Role mapping from the source to this studio

| Source role | Studio stand-in |
|---|---|
| Hermes Agent | Antigravity for Neon (builder and Neon review). Grok Bot or Grok Build for the Grok critic. Keep written handoffs in the repo so the two products can share a board without sharing context. |
| Carbon, then Hydrogen, as editor-driving builders | Neon as default builder in Antigravity + Unreal MCP. Carbon as optional upgrade. |
| Grok Devil's Advocate | Grok 4.7 adversarial critic, unchanged in spirit. |
| Opus isolated C++ worktree | Do not use Opus. If a parallel implementer lane is needed later, use a second Neon or Carbon worktree, still reviewed by both critics. |
| Human feel-gate and art direction | the owner, on the same hardware the player will use if that is practical. |
| `goose-deuce` board, deviations log, and gates | Adopt the public kit's ideas (TASKS.md, deviations log, coverage floor, one task per commit) inside the project repo. The public templates are a starting point, not a jam-verbatim snapshot. |

### Setup steps to stand this up later

Do not install or buy anything until the owner says to proceed. When that happens, the order is:

1. Confirm the machine (see prerequisites). Unreal Editor and the MCP server must run on that machine. The measured Mac mini (M4, 16 GB, about 32 to 35 GB free) needs an external SSD or a bigger machine for Unreal; run the Godot plus Blender pilot first.
2. Install a current Unreal Engine 5.9 (or later) build that includes Unreal MCP. Enable **Unreal MCP** and **All Toolsets**, set `TargetAllowList` to Editor, and confirm Auto Start Server on `http://127.0.0.1:8000/mcp`.
3. Open Antigravity under the Google AI Pro account, sign in, and add the official `unreal-mcp` entry to `mcp_config.json`. Verify with a trivial editor action (for example, spawn a sphere) before any real work.
4. Scaffold a clean project repo: `TASKS.md`, `docs/PLAN.md`, a deviations log, a coverage floor, and `gate.sh` or an equivalent runnable gate. Declare any pre-written prompts and scripts if the work is ever submitted to a jam.
5. Write two Antigravity profiles or session prompts: **Builder (Neon)** and **Review (Neon, findings only, new session)**. They must not share a thread.
6. Write a Grok critic session prompt (Layer A plus Layer B above) and a handoff file path both sides will use.
7. Agree the conflict rules in this section as project law, including "human feel-gate is the only feel sign-off."
8. Run the first-playable pilot below before committing to a larger production loop.

### Prerequisites

- **Google AI Pro** (or a higher Google tier) so Neon can run in Antigravity. Carbon may require a higher tier than Pro; confirm at signup time, and treat Carbon as optional until that is verified.
- **Grok Super**, already in use, for Grok Bot, Grok Build, and the critic sessions.
- **A capable local machine for Unreal.** Official Unreal MCP is loopback-only. Grok cloud agents and any off-machine session cannot legally or safely be pointed at a remote editor MCP port (no auth, bind is `127.0.0.1` by default). The builder has to be on the same computer as the editor.
- **Hardware, especially a Mac mini.** Official Unreal Engine 5.9 macOS requirements: minimum macOS Sonoma 14.5; recommended memory 32 GB, minimum 16 GB; recommended processor Apple Silicon M3; minimum M1 or M2 depending on rendering features. Nanite and Virtual Shadow Maps are M2+ (beta). Hardware ray tracing and MegaLights are M2+ (experimental). **Measured on 6 December 2026** with read-only commands on a reference Mac mini: Mac mini (Mac16,10), Apple M4, 16 GB unified memory, macOS 26.6.2, about 32 GiB of free disk, Xcode 27.2 installed. **Reading against the official page.** The M4 is above the recommended M3 and covers the M2+ features. 16 GB is exactly the official minimum and half the recommended 32 GB. Epic's page names Sonoma 14.5 as the minimum and Sequoia as the latest recommended macOS and does not mention macOS 26, and it lists Xcode 26.0 to 26.1.1 with 26.4 incompatible, so whether macOS 26.6.2 and Xcode 27.2 work with Unreal 5.9 is unverified. **Disk.** A rough estimate for an Unreal install is about 40 to 60 GB (a secondary source gives 30 to 40 GB for a minimal install and over 100 GB for a full one), before project files, the derived data cache, and packaged builds. That does not fit comfortably in 32 to 35 GB free next to Unity (18 GB already installed there), Blender, and the agent tools. **Conclusion: Unreal on this Mac mini needs an external SSD or a bigger machine, and it is not the first pilot.** The recommended first pilot on the Mac mini is Godot plus Blender, then Unity; see the [README](README.md) and the [combo playbook](combo-pipelines-playbook.md).
- **If the Mac mini cannot host Unreal** (the measured free disk and the 16 GB floor say it cannot comfortably), options to consider later, with no purchase now: an external SSD for the Unreal install and project (whether 16 GB of memory is then enough remains to be tested), a Mac with more memory and storage, a Windows workstation or laptop that meets the Windows recommended 32 GB and a DirectX 12 GPU, or a rented Windows GPU machine with both the editor and Antigravity installed on that same machine.
- **Input device for the feel-gate.** The source used a PS5 DualSense. Use whatever controller or input the shipped game will actually use.
- **Optional art tools,** only if the pilot needs them: Blender, a Meshy or Fab account, and a way to inspect frames (the source used `vision_analyze` and ffmpeg).
- **Xcode** on Mac if compiling C++ (official 5.9: minimum Xcode 26.0, recommended 26.1.1; Xcode 26.4 is documented as incompatible). The measured Mac mini has Xcode 27.2, which Epic's page does not list; check compatibility before relying on it.

### First-playable pilot plan

Goal: prove the loop, not make a game. One short, playable verb on a blank or nearly blank map, in a fresh repo, with all three model roles and a human feel-gate.

1. **T-000 — Scaffold and gates.** Empty Unreal project, All Toolsets, a trivial automated test, a coverage floor set to the measured baseline (not a wish), and a packaging smoke for the actual platform of the machine (Mac and/or Win64). Grok reviews scope here. Explicitly out of scope: web or Wasm, open world, multiplayer, and storefront work.
2. **T-001 — One player verb.** Example: a pawn that can start, stop, and turn in PIE, or a single jump or camera move, with tests for the math. Neon builds it through MCP. No hero art required.
3. **Human feel-gate.** The owner plays T-001 on the real input device for a few minutes. If it feels wrong, that is a failed gate, not a suggestion. Only then is a second verb allowed.
4. **Neon review, new session.** Handoff plus staged diff plus gate output. Findings only.
5. **Grok adversarial pass** on the same handoff. Scope, feel-gate completeness, deviations, and a merge recommendation.
6. **Resolve per the conflict rules.** Merge only if the gate is green and any conflict has an owner decision.
7. **Stop and write down what broke.** If MCP, Antigravity, the Mac mini, or the handoff between Grok and Neon is the weak point, fix the setup before adding art pipelines (Meshy, Blender, Fab).

Success is a green gate, a logged feel-gate, two distinct critic reports, and a short note on what to change. It is not a vertical slice of a commercial game.

---

## Open questions and unverified items

- How Grok was wired during the jam (Hermes `delegate_task`, a separate chat, an API call, or something else). The tag "wow" on some Grok task lines is also unexplained.
- The verbatim critic prompt and the exact "4 meta-tool MCP" server list.
- Whether the public goose-deuce templates match the jam repo's `AGENTS.md` and `goose-deuce.md`, or were edited when the kit was extracted on 21–25 November 2026.
- The full prompt history claimed on itch. It is not on the public Glass Box page as raw prompts.
- Experiment V3 (Carbon + Kaigen3D): planned, not found in public posts through 5 December 2026.
- Jam placement and partner prizes: still open until 29 January 2027.
- Whether the 8 December 2026 Seattle talk adds process detail that is not in the Glass Box log.
- The Day 3 YouTube recap was not transcribed for this playbook; it may add color but is unlikely to replace the task log.
- Official Rules PDF: §7(h) wording here is from secondary quotations, not from a PDF retrieved in this pass.
- Whether Google AI Pro, as opposed to Ultra, actually includes Carbon in Antigravity at the time of setup. Neon as primary builder does not depend on that answer; Carbon as an upgrade does.
- Whether Unreal 5.9 runs acceptably on a 16 GB Apple M4 Mac mini with macOS 26.6.2 and Xcode 27.2, neither of which Epic's requirements page lists. The disk figure (about 32 to 35 GB free) says an external SSD or a bigger machine is needed regardless.
- Whether a later studio pass should let Grok (or a second Neon/Carbon session) implement in an isolated worktree, as the source sometimes did. That is a separate decision from the primary critic role.

---

## Appendix: primary sources

- LeRoy, Day 1 X post and Glass Box note, 13 November 2026, 4:18 AM CT: https://x.com/austonion/status/2121185875958595990 and https://x.com/austonion/status/2121185879687614679
- Glass Box telemetry log: https://snoobiejunes.github.io/gamejam/
- itch product and disclosure: https://snoobiejunes.itch.io/under-the-mountain
- 2026 Epic AI MegaJam page: https://itch.io/jam/2026-epic-ai-megajam
- X replies on Hydrogen, Hermes, Mac packaging, and remaining vision, 14–19 November 2026, from `@austonion`
- goose-deuce public kit: https://github.com/SnoobieJunes/goose-deuce
- Epic, Unreal MCP in Unreal Editor (5.9): https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor
- Google, Use Antigravity with Unreal MCP: https://developer.android.com/games/engines/unreal/unreal-mcp-antigravity
- Epic, macOS development requirements (5.9): https://dev.epicgames.com/documentation/unreal-engine/macos-development-requirements-for-unreal-engine
- Epic, 5.9 Preview known issues (All Toolsets; Mac/Linux Wasm files): https://forums.unrealengine.com/t/preview-2-unreal-engine-5-9-preview/2852840
