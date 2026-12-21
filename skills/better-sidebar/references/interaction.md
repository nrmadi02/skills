# Interaction and accessibility

## Decide which state owns the behavior

Describe what remains visible, what can open, and what dismisses it. Use the existing product vocabulary. Track only independent facts.

| Fact | Typical owner | Common mistake |
| --- | --- | --- |
| Current destination or selected tool | Router or application selection | Hover changes the current page indicator |
| User preference, pinned state, saved width | Shell or preference store | A temporary expansion overwrites the saved value |
| Available presentation | Container size, device and product rules | A breakpoint opens a drawer without intent |
| Expanded branches | Navigation context and explicit choices | Selection forces an inline branch open in the compact rail |
| Temporary panel | Trigger, pointer intent and focus | An old timer closes a newer panel |
| Visual transition | Animation driver | A completion callback overrides a newer user action |

Keep preferences, live interaction, and animation progress separate. Derive geometry from the current state. Test a resize while open, closed, and in flight. Changing a width should preserve the user's open state unless previewing a size is deliberate.

## Match semantics to the control

For web navigation, start with a labeled navigation landmark, lists, real links and disclosure buttons. Mark the current link with `aria-current="page"` where applicable. Use a separate disclosure control if the parent also navigates. On a disclosure button, keep `aria-expanded` in sync with visibility. If using `aria-controls`, reference the correct unique ID. Preserve built-in semantics when a native control already exposes the state. Give icon-only controls stable accessible names. Hide decorative duplicates from assistive technology.

| Pattern | Expected behavior |
| --- | --- |
| Ordinary links and disclosures | Tab and Shift+Tab follow meaningful order. Enter follows a link. Enter or Space toggles a button. Optional arrow shortcuts supplement normal navigation. |
| Non-modal anchored list | Make every child reachable from its trigger, including across portals. Escape dismisses the transient layer and restores the trigger when appropriate. Preserve a way to tab out. |
| Collapsed icon rail | Keep names when labels disappear. A leaf follows its link, a group exposes an operable trigger. Test Enter or Space without hover, then Tab into a disclosure. |
| Nested flyout | Escape closes the deepest transient panel first and restores its live trigger. A second Escape can dismiss the parent. Test reverse traversal and avoid closing an ancestor while focus enters a child portal. |
| [Application menu](https://www.w3.org/WAI/ARIA/apg/patterns/menubar/) | For a real menu widget, move focus into the open menu, use arrows according to orientation and Escape back to the parent. Tab leaves the composite. Ordinary site links do not need menu roles. |
| [Tree](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) | For a vertical tree, Up/Down traverse visible nodes. Right expands or enters a branch. Left collapses or moves to its parent. Respect the tree's distinct focus and selection model. |
| [Toolbar](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/) | Tab enters and leaves the group. Test arrow movement along its axis and preserve keys needed by embedded controls. |
| Modal drawer or sheet | Give it a name, move focus inside, contain keyboard traversal, make the background unavailable, provide a visible close control, and support Escape or platform Back. Restore focus to a visible opener or the next logical destination. |
| Persistent or non-modal panel | Allow focus to move between panel and content. Preserve an accessible way to reopen a fully hidden panel. |

On native platforms use the equivalent navigation, disclosure, focus, back, accessibility and reduced-motion APIs. Check keyboard, screen reader and touch behavior separately. Keep existing component-library keyboard handling unless a demonstrated gap needs correction.

## Trace cancellation, navigation and removal separately

Record the focused control, current destination and open branches before and after each action. Test the next Tab and Shift+Tab as well as the immediate result. Use the [accessibility guide](accessibility.md) for evidence and applicability.

- **Cancel.** Restore a visible trigger for keyboard dismissal when appropriate. If it disappeared, choose the nearest meaningful surviving control. A pointer leaving a panel should not steal focus from another task.
- **Select.** Preserve the router's focus policy. In a client-routed shell, a new heading may be the logical destination. Verify the replacement content is available before moving focus and prevent exit callbacks from moving it back.
- **Change context.** Try a deep link, Back and a workspace switch. Keep the route and current marker consistent as the sidebar changes. Leave unrelated focus alone. Test interrupted transitions and a late response from the previous context.
- **Remove a focused action.** With approved fixtures, revoke access while Refunds has focus. Prevent activation immediately. If the group survives, consider its trigger or an adjacent permitted item. If the group disappears, choose a valid sibling or the fallback page heading. Recheck after rendering and after animation cleanup. Do not expose revoked content or focus hidden nodes.

Keep the component library's established keyboard model and account for directionality. Avoid intercepting a global key when only the active layer owns it.

## Follow the pointer all the way to the child

1. Give groups and leaf destinations different behavior. A leaf can show a tooltip. A group needs an actionable panel, with click or tap and keyboard paths independent of hover.
2. Keep a path between trigger and popup. Test slow diagonal movement across adjacent rows and a fast sweep across several icons. Use a short grace period or a directional corridor only when needed. Cancel stale timers on re-entry, target changes and disposal.
3. Avoid moving keyboard focus on hover. While focus is inside the popup, incidental pointer movement must not replace its contents. Treat trigger and portaled content as one interaction boundary.
4. Distinguish temporary expansion from explicit pinning. In hover-only mode, a toggle may open a preview without pinning it. A pointer click that leaves focus on a button should not accidentally keep it open forever. Protect users actively navigating by keyboard.
5. On selection, commit the destination promptly. Retire outgoing controls from focus and hit testing before playing an optional visual exit. Move focus to a valid destination. A pointer remaining over the old area must not resurrect it.
6. On dismissal, close the innermost relevant layer first. Prevent immediate reopening from the same stationary pointer or restored focus. A fresh interaction can reopen it.

Place the popup relative to the actual trigger. Check scroll containers, clipping, viewport edges, zoom and right-to-left layouts. Reposition or dismiss when its anchor leaves the visible region. Keep long lists scrollable and the focused item visible.

## Cross a breakpoint deliberately

Check both directions while a group is open and while a transition runs. Retire obsolete overlays and release focus traps, scroll locks, pointer capture and listeners. Preserve the active destination and restore the correct desktop preference. Offer a non-drag way to resize where applicable. Test touch on wide screens as well as narrow screens.

Web references include [disclosure navigation](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/) and [modal dialogs](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).
