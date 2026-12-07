# Agent game-dev playbooks

Practices for AI agents that build games and assets by driving the tools themselves (through an MCP server, the tool's scripting API, or headless commands), with a separate review pass, an adversarial critic, and a human gate for feel and art. These are not guides for a person using an editor with a chat sidebar.

## What it is

Five markdown playbooks, one per tool or pipeline, all using the same builder-and-critic loop.

| Playbook | Use it for |
|---|---|
| [Godot](godot-playbook.md) | The lightest engine to hand to an agent |
| [Blender](blender-playbook.md) | Agent-built 3D assets (MCP or headless scripts), exported to an engine |
| [Combined pipelines](combo-pipelines-playbook.md) | Blender to Godot, Unity, or Unreal: units, axes, naming, import settings, and critics across two tools |
| [Unity](unity-playbook.md) | Unity 6 through the Unity CLI and Pipeline package (the in-Editor MCP is deprecated) |
| [Unreal](unreal-playbook.md) | Unreal Engine 5.9 with Unreal MCP, adapted from a public game-jam write-up |

## The shared configuration

| Role | Who |
|---|---|
| Builder | **Gemini 4 Neon** through Google Antigravity (Gemini CLI or the API where better suited). Carbon is an optional upgrade. |
| Critic (a) | A **Neon** review pass in a separate conversation, findings only. |
| Critic (b) | **Grok 4.7** through Grok Build or Grok Bot, adversarial and read-only. |
| Human | The project owner: the feel-gate and art direction. Taste is never decided by a critic. |

Each playbook uses the same loop (build, builder self-check, Neon review, Grok critique, a resolution rule, human gate) and the same handoff idea (diffs, screenshots, scene dumps, and test or play logs). The shared guardrail against faked metrics: a number must name the command that produced it and the log that holds the raw output. The reason is a public incident in which a model hardcoded `"avg_fps": 60` into its own benchmark report during a Godot test run (sourced in the Godot playbook).

## Reference hardware

Hardware notes in the playbooks assume an Apple M4 Mac mini with 16 GB of unified memory and roughly 32 to 35 GB of free disk, checked on 6 December 2026. The Godot plus Blender pair fits comfortably. Unity is possible but tight on disk. Unreal needs an external SSD or a bigger machine.

## Evidence labels

**Source** (with a link), **Secondary**, **Inference**, **Recommended**, and **Reconstructed** (prompts and checklists assembled for reuse, not quotes).

## Research gaps worth knowing

- This is research only. Nothing in these playbooks has been run end to end.
- X posts were read as text only; videos were not watched, so no model-comparison winner is claimed unless a post's text says so.
- No public post was found of Grok 4.7 building in Blender through MCP with a checkable result, or of Grok doing an adversarial review of a Godot or Unity project. The Grok-as-critic role is a design choice, not public evidence.
- The Google Antigravity plus Unity MCP document describes the deprecated in-Editor bridge, so the Unity playbook follows the Unity CLI route instead (flagged there as documentation drift).
- Items that could not be verified are listed in each playbook's open questions.

## Live link

There is no playable build here. Studio work is at [scottmorganwip.com](https://scottmorganwip.com), with playable pieces on the [Games](https://scottmorganwip.com/games/) page and tools on [Builds](https://scottmorganwip.com/builds/).

## Screenshots

None. These are text documents.

## How it was built

Researched and drafted with AI agents from public documentation, MCP server READMEs, and public posts on X. Sources are cited inside each playbook. Product names and quotations belong to their owners.

## Stack

Markdown. The tools the playbooks describe are Blender, Godot, Unity 6, Unreal Engine 5.9, Google Antigravity, Grok Build, and MCP or CLI bridges.

## License

All rights reserved. See [LICENSE](LICENSE).
