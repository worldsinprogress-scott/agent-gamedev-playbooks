# Game Dev Core Roster

![Studio](https://img.shields.io/badge/Studio-Worlds%20In%20Progress-1f6feb)
![Lane](https://img.shields.io/badge/Lane-Game%20Development-2ea043)
![Format](https://img.shields.io/badge/Curated-Signal%20Over%20Clutter-8957e5)

This is the core tooling roster for Worlds In Progress Studio's game development lane, curated for signal rather than clutter. Each entry earns its spot on two criteria: real production leverage for a solo-plus-agent studio, and clean fit with deterministic, verifiable workflows.

## Industry Standard

Tools and practices proven across top studios that keep builds reliable, assets safe, and bugs grounded in real telemetry.

| Tool | Role | Why it matters |
|---|---|---|
| **[Sentry](https://docs.sentry.io/platforms/godot/)** | Automated crash and error reporting for Godot, Unity, and Unreal (free Developer tier) | Gives human and AI developers real stack traces and crash logs inside a tight fix-and-verify loop instead of guessing at bugs. |
| **[Perforce P4](https://www.perforce.com/products/p4/free-version-control)** | AAA version control with exclusive file locking and streams for large binary assets (free up to 5 users; self-hosted) | Industry backbone once 3D models, scenes, and Unreal builds outgrow Git, preventing painful binary merge conflicts. |
| **CI/CD Practice ([GameCI](https://game.ci/docs/cli/build/) + [itch.io `butler`](https://itch.io/docs/butler/pushing.html))** | Automated headless builds, test gates, and delta-patch dry-run uploads to private pages | Enforces repeatable command-line pass/fail verification and safe `--dry-run` previews that fit cleanly before any live ship gate. |

## Specialist Picks for WIP Studio

Targeted tools that play directly to a prose-first, agent-assisted studio without adding heavy infrastructure overhead.

| Tool | Role | Why it matters |
|---|---|---|
| **[Ink + `inklecate`](https://github.com/inkle/ink)** | Text-first branching narrative language with a CLI compiler outputting JSON and verifiable exit codes | Cleanest novel-to-game narrative bridge for prose-first fiction and narrative lanes, readable and writable by both authors and agents. |
| **[LDtk](https://ldtk.io/)** | Open-source 2D level editor exporting plain JSON backed by an official validation schema | Lets agents generate, edit, and deterministically schema-check 2D level data without fighting opaque binary formats. |
| **[Diversion](https://www.diversion.dev/indie-pricing)** | Git-compatible hosted version control built for large game binaries (free up to 5 users if revenue is under $100K) | Delivers Perforce-style binary handling without running a self-hosted server, ideal while a studio stays lean. |

## Related References

Game engines (**Unreal Engine**, **Unity**, **Godot**, and **three.js**) and the AI development layer (**Grok Build**, **GPT-6.3 Astra**, and **Orca**) are covered in dedicated playbooks and comparisons linked from the [Agent Game-Dev Playbooks Index](README.md).
