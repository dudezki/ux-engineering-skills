# M009 — Primary Button Design

## Use when

Designing or auditing the main action in a form, dialog, or screen.

## Method

1. **Size.** Start with a 48px minimum height and 24px inline padding where the layout allows. Let the button grow with text size and localization. Check the actual hit area on touch devices.
2. **Label.** Use a specific verb and object in sentence case, such as “Save changes”. Start with the design system's semibold control text style. Keep the accessible name consistent with the visible label.
3. **Color and contrast.** Use the accent for the primary action when it remains distinct on both base and supporting surfaces. See [Color Hierarchy](color-hierarchy.md) for assigning palette roles. Aim for at least 4.5:1 between ordinary label text and its fill. Aim for at least 3:1 against adjacent colors for any visual boundary needed to identify the control. Keep keyboard focus visible and test supported themes and states.
4. **Depth.** Where the design system uses elevation, coordinate a subtle upper highlight and downward shadow with the surface. Give the pressed state a visibly different treatment.
5. **Shape and icon.** Use the existing radius and spacing tokens. For a pill, use a radius of at least half the rendered height. If an icon helps recognition, use one and start with a 10px gap. Hide a redundant icon from assistive technology.
6. **Feedback.** Show a pressed response promptly, aiming for about 100ms or less. Keep optional transitions short and respect reduced-motion preferences. For asynchronous actions, show pending feedback when needed, prevent duplicate submissions, and present success only after confirmation. Keep failure and retry understandable through text or accessible status feedback.
