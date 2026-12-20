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

For web navigation, start with a labeled navigation landmark, lists, real links and disclosure buttons. Mark the current link with `aria-current="page"` where applicable. Use a separate disclosure control if the parent also navigates. Expose expansion state and keep any control references valid. Give icon-only controls stable accessible names. Hide decorative duplicates from assistive technology.

| Pattern | Expected behavior |
| --- | --- |
| Ordinary links and disclosures | Tab and Shift+Tab follow meaningful order. Enter follows a link. Enter or Space toggles a button. Optional arrow shortcuts supplement normal navigation. |
| Non-modal anchored list | Make every child reachable from its trigger, including across portals. Escape dismisses the transient layer and restores the trigger when appropriate. Preserve a way to tab out. |
| Application menu, tree, or toolbar | Use its full established focus and arrow-key model only when the product genuinely implements that widget. Respect direction, orientation and existing library behavior. |
| Modal drawer or sheet | Give it a name, move focus inside, contain keyboard traversal, make the background unavailable, provide a visible close control, and support Escape or platform Back. Restore focus to a visible opener or the next logical destination. |
| Persistent or non-modal panel | Allow focus to move between panel and content. Preserve an accessible way to reopen a fully hidden panel. |

On native platforms use the equivalent navigation, disclosure, focus, back, accessibility and reduced-motion APIs. Check keyboard, screen reader and touch behavior separately. Keep existing component-library keyboard handling unless a demonstrated gap needs correction.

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
