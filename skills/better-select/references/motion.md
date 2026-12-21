# Motion and performance

## Decide whether the select should animate at all

Start from the project's motion tokens and how often people use the field. Frequent data entry, keyboard actions, and `prefers-reduced-motion: reduce` should open and close immediately (`0 ms`). Native `<select>` controls use OS pickers; a request for a smoother chevron rarely justifies replacing a working native control.

| Context | Option to evaluate | Watch for |
| --- | --- | --- |
| High-frequency forms or keyboard use | Instant (`0 ms`) | Adding animation lag to rapid keyboard or repeated entry |
| Pointer-opened custom popup | Subtle scale (`0.96 -> 1`) from resolved anchor origin + opacity, or a short directional slide (`4–10 px`) | Starting from `scale(0)`, sliding opposite to flipped side, or conflicting with positioner `transform` |
| Minimal surface | Short opacity fade (`90–140 ms`) | Contrast checks firing mid-fade before settled opacity |
| Clipped reveal | `clip-path: inset(0)` open vs `inset(0 0 100% 0)` closed | Using `clip-path: none` open (breaks exit interpolation!) or clipping the active row for keyboard users |
| Chevron indicator | Short `transform: rotate(180deg)` synced to open state | Rotating without `prefers-reduced-motion` guard or rotating on layout shift |

Where no project tokens exist, use `120–200 ms` `ease-out` for entry and a shorter `80–150 ms` exit as a starting point. Animate only composite-friendly properties (`transform`, `opacity`, or a tested `clip-path`). Avoid `transition: all`, layout properties (`height`, `padding`, `margin`), and per-row stagger delays that make long lists feel sluggish.

## Audit motion in an existing select

Always inspect the actual implementation first: who owns open state, DOM presence, anchor positioning, highlighted row, and scroll. Treat exported Lab presets as a comparison reference for custom surfaces, never as proof of a production defect.

### 1. Capture the fault

Run this sequence on the real control:
- Open normally, close at ~25–50% of entry, reopen during exit, click outside mid-transition, choose an option quickly, and press `Escape` mid-flight then `Tab` away immediately.
- Repeat near a bottom viewport edge (flipped above trigger), after scrolling to the last option, and with the longest label.
- Compare normal speed (`1×`) with slowed playback (`0.25×`) or frame stepping. Confirm the defect at real speed before rating impact.

### 2. Measure before diagnosing

Record the trigger rect, anchored popup edge relative to the trigger, computed `opacity`, `transform`, `clip-path`, active option, scroll position, and focused element before and after the suspect frame. Inspect live animations with devtools or `element.getAnimations()`. Separate intentional overshoot or slide from a layout jump. A single screenshot or illustrative timeline cannot establish the cause.

### 3. Trace the symptom

| Symptom | Check in code and DOM | Narrow fix |
| --- | --- | --- |
| Flash on first open | Missing `@starting-style` / initial closed style, measurement after first paint, duplicate mounts | Hide or apply initial closed pose before first paint; commit placement before revealing |
| Jump on close or reversal | Exit animation restarts from `100%` open instead of current pose; positioner `transform` collides with surface animation; `transform-origin` ignores flip side; scrollbar width shifts layout | Use CSS transitions or retargetable animations that reverse from current pose; keep positioning on anchor wrapper and animate inner surface; derive origin/slide from resolved side |
| Abrupt clip on close | Non-interpolable pair (`clip-path: none` -> `inset(...)`) or immediate `display: none` without `allow-discrete` / presence exit | Match `clip-path: inset(0)` at open state and `inset(0 0 100% 0)` (or flipped edge) at closed state; coordinate unmount with exit end |
| Blocked click or stale close | Exiting popup still receives pointer events; old timer/callback unmounts a reopened list | Set `pointer-events: none` and remove focusability on exiting nodes; cancel stale completion handlers when state flips |
| Selection or scroll jumps | Scrolling runs before popup mounts or option keys change across renders | Scroll active row after mount/layout with stable option keys |

### 4. Protect responsiveness and interruption

- Never delay input handling, value commits, or focus restoration to wait for an exit animation.
- Complete focus and cleanup work even when `transitionend` never fires (reduced motion, `0 ms`, or immediate unmount).
- Keep keyboard opens, arrow navigation, and `prefers-reduced-motion: reduce` immediate.

## Diagnose performance issues

Compare opening, scrolling, and selecting with realistic page content and option counts before optimizing.

- **Sluggish open or hover.** Check whether highlighting an option re-renders the entire parent form, recomputes expensive option filters on every pointer move, or forces synchronous layout reads inside loops.
- **Large lists.** Measure frame times and interaction latency before virtualizing. Avoid blanket `will-change` on every row.
- **Leaks across cycles.** Verify resize observers, scroll listeners, portal nodes, and timers are cleaned up when the popup closes or unmounts.

Report actual measurements (workload, browser/device, metric, limitations) for any smoothness or performance claim. Never assert "60 fps" or "smooth" from code inspection alone.
