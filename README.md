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
| M008 | Shadows and Surface Elevation |
| M009 | Primary Button Design |

All methods are part of one skill. Each reference in `ux-engineering/references/` can be consulted independently.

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

Installation is manual.

## Contributing

Improvements, new methods, and real-world cases are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately as described in [SECURITY.md](SECURITY.md).
