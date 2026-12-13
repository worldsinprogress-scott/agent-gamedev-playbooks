# WIP Studio — Complete Game Dev Tooling Suite

*Snapshot from the December 12, 2026 studio review. Documents the full set of engines, middleware, pipelines, existing studio assets, and AI orchestration tools evaluated — including items reviewed but not selected for the narrowed core roster.*

---

## 1. Engines

| Engine | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **Unreal Engine 5.9** | High-end 3D engine with MCP editor automation support | `standard` | `evaluating` | Primary target for AAA-ambition 3D prototypes paired with builder-critic MCP workflows. |
| **Unity 6** | Cross-platform 2D/3D engine with broad C# and mobile/desktop ecosystem | `standard` | `shortlisted` | Strong general-purpose 3D/2D workhorse; stays gated until a first-playable packet is signed. |
| **Godot** | Lightweight open-source 2D/3D engine with text-first scenes and GDScript/C# | `standard` | `shortlisted` | Cleanest fit for fast indie 2D/stylized 3D loops and agent-friendly plain-text scene diffs. |
| **three.js** | Browser-native WebGL/WebGPU 3D JavaScript library | `specialist` | `installed` | Ideal for zero-install web playables, interactive demos, and instant browser iteration. |

---

## 2. Industry Standard Tooling

| Tool / Practice | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **Sentry** | Cross-engine crash reporting, stack traces, and runtime error telemetry | `standard` | `shortlisted` | Catches real player crashes in packaged builds across Unity, Unreal, Godot, and web games. |
| **Perforce (P4)** | Enterprise version control for large binary game assets and file locking | `standard` | `discussed` | Industry standard for large 3D studios, though heavier than needed right now compared to lighter VCS options. |
| **CI/CD (GameCI + itch.io `butler`)** | Automated build pipelines (GameCI) paired with incremental delta uploads (`butler`) | `standard` | `shortlisted` | Automates repeatable builds and fast playtest distribution without manual zipping or uploads. |

---

## 3. Specialist Picks

| Tool | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **Ink + `inklecate`** | Open-source narrative scripting language and CLI compiler for branching dialogue | `specialist` | `shortlisted` | Natural bridge from WIP Studio's fiction and narrative lanes straight into Unity, Godot, and web games. |
| **LDtk** | Modern 2D level editor with clean JSON output and auto-layer rules | `specialist` | `shortlisted` | High-speed 2D map authoring whose JSON format is easy for both humans and coding agents to inspect. |
| **Diversion** | Cloud-native version control designed specifically for game engines and large binaries | `specialist` | `shortlisted` | Lighter, modern alternative to Perforce for handling binary game assets without heavy server admin. |

---

## 4. 3D Asset & Pipeline Tools

| Tool / Workflow | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **Blender** | Open-source 3D modeling, rigging, animation, and Python-scriptable DCC suite | `standard` | `in-studio` | Core free 3D asset pipeline with headless Python scripting for repeatable agent-assisted exports. |
| **Combined Pipelines** | Cross-tool handoff specs linking Blender/3D assets into Unreal, Unity, Godot, and web | `specialist` | `in-studio` | Standardizes scale, rig, material, and export checks so generated or authored assets import cleanly. |

---

## 5. Already in Studio

| Studio Asset | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **HyperFrames video rendering skill** | Deterministic HTML/CSS/JS motion-graphics and trailer/promo rendering workflow | `in-studio` | `installed` | Ready for repeatable game trailers, UI demos, and composited promotional clips. |
| **8 Agent Game-Dev Playbooks** | Operational guides: Index, Decision Tree, three.js, Godot, Unity, Unreal, Blender, and Combined Pipelines | `in-studio` | `installed` | Provides the studio's baseline agent-execution doctrine across every major engine and 3D pipeline. |
| **Interactive Knowledge Tree Page** | Visual studio reference mapping 6 pillars and 44 nodes across game design and AI dev | `in-studio` | `installed` | Serves as the private high-level map for navigating studio game-dev capabilities and next steps. |

---

## 6. AI Layer Under Evaluation

| Tool / Model | Role | Adoption Level | Status | Fit for WIP Studio |
| --- | --- | --- | --- | --- |
| **Grok Build** | Autonomous cloud/local coding agent workflow for repo builds and web playables | `evaluating` | `evaluating` | Already proven on HTML5 studio playables; under review alongside broader AI tier upgrades. |
| **GPT-6.3 Astra** | Frontier reasoning and coding model evaluated for heavy game-dev architecture and code | `evaluating` | `evaluating` | Candidate high-capability coding brain for complex engine work and multi-file systems. |
| **Gemini 4 Neon** | Multimodal reasoning and coding model evaluated for code, vision QA, and heavy context | `evaluating` | `evaluating` | Candidate for large-context codebase analysis and multimodal visual checks. |
| **Orca (on Mac Mini)** | Local multi-agent desktop cockpit built on isolated git worktrees for user-supplied CLIs | `evaluating` | `evaluating` | Free, open-source harness for racing and comparing coding CLIs side by side without vendor lock-in. |

---

## 7. Size & Footprint Reference — Ink Ecosystem

*Verified from GitHub releases and npm registry on December 12, 2026.*

| Distribution Form | Version / Source | Approximate Footprint | Notes |
| --- | --- | --- | --- |
| **Core `inkle/ink` GitHub repo** | `inkle/ink` (`master`) | **8.9 MB** | Full git history, C# compiler, and C# runtime source. |
| **`inklecate` CLI (macOS universal)** | `v1.2.1` (`inklecate_mac.zip`) | **54.2 MB** | Self-contained universal binary bundling the .NET runtime. |
| **`inklecate` CLI (Linux / Windows)** | `v1.2.1` zip releases | **27.5 MB** (Linux) / **25.3 MB** (Windows) | Self-contained CLI zips with bundled .NET runtime. |
| **Unity plugin (`ink-unity-integration`)** | `v2.0.0` `.unitypackage` | **992 KB** (`0.97 MB`) | Shipped Unity package (full git repo with history is 53.3 MB). |
| **JavaScript / web runtime (`inkjs`)** | `v2.4.0` (npm) | **6.6 MB** unpacked | Includes types, ESM/CJS builds, and compiler; bundled game runtime is a fraction of this. |
| **Godot 4 C# addon (`godot-ink`)** | `paulloz/godot-ink` repo | **518 KB** | Lightweight C# wrapper around the official Ink runtime. |
| **Godot GDScript port (`inkgd`)** | `ephread/inkgd` repo | **11.4 MB** | Full git repo including history, docs, and tests; runtime addon is a few hundred KB. |
