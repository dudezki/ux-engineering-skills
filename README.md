# UX Engineering Skills

One unified AI coding-agent skill containing modular UI/UX engineering methods, suitable for use as a reference by Claude Code, Codex, and Cursor.

## Available methods

| ID | Method |
| --- | --- |
| M001 | Optimistic UI |
| M002 | Adaptive UI Density |
| M003 | Spatial Consistency |
| M004 | Perceptual Color Interpolation |
| M005 | Team & Access Management |
| M006 | Status Badges in Data Tables |
| M007 | Color Hierarchy |

Each video contributes a **method** to the existing skill, not a separate skill package. Each method can be consulted independently via `ux-engineering/references/`.

## Installation (manual)

Clone this repository or download its ZIP from GitHub. Copy the entire
`ux-engineering/` folder, including `references/`, into the appropriate
directory at the root of your project.

| Agent | Project installation path | Documentation |
| --- | --- | --- |
| Claude Code | `.claude/skills/ux-engineering/` | [Skills](https://code.claude.com/docs/en/skills) |
| Codex | `.agents/skills/ux-engineering/` | [Agent Skills](https://developers.openai.com/codex/skills) |
| Cursor | `.cursor/skills/ux-engineering/` | [Agent Skills](https://cursor.com/docs/skills) |

Open the project in your agent and ask it to apply `ux-engineering`.

## Usage

Ask the coding assistant to apply the `ux-engineering` skill when designing, implementing, or auditing UI. It selects the relevant methods; it should not apply every method to every task.

Example: “Audit this account settings page with the ux-engineering skill. Focus on team roles, pending invitations, last-owner safety, and spacing consistency.”

## Status

The references contain original written guidance based on the source lessons. Installation is manual.
