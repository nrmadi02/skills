# Visual quality and verification

## Establish the project's visual baseline

Look at a comparable navigation surface, the actual sidebar primitives, and their computed or resolved styles. Prefer the user's explicit design direction, then established components and tokens, then repeated local conventions. If conventions disagree, show the discrepancy and explain which precedent fits this surface.

Use the project's own density, typography, color, icon family, spacing, radii, elevation and motion. Preserve intentional differences between a dense explorer and a primary navigation list. Avoid unsolicited redesigns, new themes and new component kits.

## Inspect visual relationships

- Compare the leading edge and optical center of icons, label baselines and trailing edges of badges and carets. Check the full interactive row, including its horizontal padding and focus ring.
- Distinguish current destination, expanded group, hover, pressed, focus, loading and disabled states. In a rail, the current parent may stay marked while the user explores another group. Verify relevant states remain distinguishable without color alone.
- Check the longest translated label, a three-digit count, missing icons, empty groups, nested indentation and a selected item near a scroll edge. Keep an accessible full name when truncating.
- Check narrow and wide containers, zoom or text scaling, touch targets, supported themes, forced colors and right-to-left presentation where relevant. Verify real foreground and background pairs before reporting contrast compliance.
- For floating panels check clipping, alignment with the trigger, background separation, stacking, safe areas and the path to the last item. Check a crowded footer and scrollable navigation independently.

Turn taste into evidence. Replace “spacing feels off” with a comparison such as “the badge moves the icon column on rows with counts, while the project's other lists reserve a trailing slot.” Recommend the smallest shared correction.

## Choose checks that could catch the original defect

Use the relevant rows. Add a project-specific case for unfamiliar patterns. Record which checks ran and which remain manual. For accessibility findings, follow the [evidence procedure](accessibility.md#collect-evidence) and record the platform, inputs, active state and limitations.

| Exercise | Observable outcome |
| --- | --- |
| Select a child in the current group, then one in a different group | The destination changes once. A compact inline branch stays folded throughout. On expansion, the proper branch and selection appear |
| Hover A, B, C rapidly, then cross diagonally into C | Only the intended panel remains interactive. No obsolete timer wins |
| Leave during opening, re-enter during dismissal, then select | No blink or stale close. Selection completes even under reduced motion |
| Open with the header toggle in hover mode, then leave or resize | The declared pinning policy holds. Width changes do not silently turn a preview into a permanent panel |
| Switch presentation repeatedly during animation | No forced open-then-close frame, leftover backdrop, scroll lock or invisible focus stop |
| Navigate by keyboard, dismiss, then tab onward | Focus is visible and predictable. Non-modal navigation can be exited. A modal contains traversal until closed |
| Close with Escape, then reopen and follow a link | Cancellation returns to a meaningful trigger. Navigation follows the router policy. A delayed close does not reclaim focus |
| Inspect the same control expanded, collapsed and during dismissal | The accessible name survives collapse, state reflects visibility and outgoing content cannot be activated |
| Tap without hover, select a destination, use Back | The route and panel reflect the intended mobile history behavior |
| Enter by deep link, switch context, go back while data is pending | Selection, menu, badges and actions all correspond to the latest valid context |
| Change roles while a restricted group is open | Disallowed controls cannot retain focus or be activated. A valid fallback remains available |
| Repeat the same interaction with realistic heavy content | Compare responsiveness and frame behavior under the same conditions |

For transient defects, check intermediate frames as well as endpoints. A compact list can move and return to its starting position before a final screenshot. Sample the affected coordinates through the transition, or inspect a slowed recording. Verify normal speed again.

Use the host project's test stack. Favor policy fixtures for access rules, component tests for state transitions, and user-level interaction tests for pointer paths, focus and layout. Keep the evidence honest about untested devices and assistive technologies.
