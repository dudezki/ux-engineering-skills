---
name: ux-engineering
description: Apply principled, production-oriented UI/UX engineering practices to design, implement, and audit web applications. Use for interactions, layout density, spatial consistency, typography, color transitions, palette hierarchy, surface elevation, status badges, and team access administration.
---

# UX Engineering

One unified skill with independently consultable UX methods. Apply only the relevant methods to the current UI task. Preserve the product's existing design system, accessibility standards, and authorization boundaries unless the user explicitly directs otherwise.

## Workflow

1. Identify whether the task is **design**, **implementation**, or **audit** and understand the user journey, device, and risk profile.
2. Select applicable methods from the index below; load the related reference file(s). Do not apply every method blindly.
3. Implement or propose changes using the project's framework and existing design tokens.
4. Check keyboard support, accessible labels, responsive layouts, failure states, and server-side validations where relevant.
5. In an audit, report concrete violations, severity, affected element, and proposed remediation. Distinguish observed facts from recommendations.

## Method index

| ID | Method | Read when |
| --- | --- | --- |
| M001 | [Optimistic UI](references/optimistic-ui.md) | Users update reversible state and expect immediate feedback. |
| M002 | [Adaptive UI Density](references/adaptive-ui-density.md) | Building data-dense tables, admin workspaces, or configurable views. |
| M003 | [Spatial Consistency](references/spatial-consistency.md) | Establishing spacing, alignment, or component hierarchy. |
| M004 | [Perceptual Color Interpolation](references/perceptual-color-interpolation.md) | Designing gradients or animated color transitions. |
| M005 | [Team & Access Management](references/team-access-management.md) | Building members, seats, invitations, or role-management UI. |
| M006 | [Status Badges in Data Tables](references/status-badges.md) | Designing or auditing a status column in a data table. |
| M007 | [Color Hierarchy](references/color-hierarchy.md) | Assigning dominant, supporting, and accent colors across a screen. |
| M008 | [Shadows and Surface Elevation](references/shadows-and-surface-elevation.md) | Defining shadow tokens or separating surfaces across themes. |
| M009 | [Primary Button Design](references/primary-button-design.md) | Designing or auditing the primary action in a form, dialog, or screen. |
| M010 | [Interface Typography](references/interface-typography.md) | Choosing fonts, defining type scales, or verifying font delivery. |

## Cross-cutting rules

- Prioritize clarity and consistency over ornamentation.
- Never represent unconfirmed operations as committed facts.
- Treat access permissions, seat availability, and ownership protection as **server-enforced invariants**, not just UI choices.
- Follow established accessibility requirements and test with touch, keyboard, and pointer input as appropriate.
- Prefer progressive enhancement and feature detection to assuming platform support.
