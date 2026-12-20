# Motion and performance

## Choose motion for the task

Start with the project's motion tokens and platform conventions. Frequent navigation may need little or no motion. Identify what the user needs to track, then choose the smallest change that makes it legible.

| Situation | Option to evaluate | Watch for |
| --- | --- | --- |
| Collapse to icons | Anchor the icon column, clip a single-line label region and fade labels before space runs out | Wrapping text, moving hit areas, badges pushing icons |
| Hide the entire panel | Translate an overlay, or change the reserved width when content is meant to reflow | A hidden focus target, squeezed text or page-wide layout work |
| Hover expansion | Expand over the page when keeping the underlying layout still is intended | An invisible hover zone, flicker at the edge or a toggle that silently pins |
| Switch compact submenus | A shared panel can travel between anchors with a constant width and a brief content fade | A height change can still cause a visible jump |
| Different-sized submenus | A morphing panel can interpolate its measured bounds and crossfade content | Distorted glyphs, transient scrollbars, stale measurements and expensive layout |
| Change contextual navigation | Replace the relevant region, preserving orientation with a stable heading or back affordance | An entire shell replaying its entrance on every route |

Keep the user's chosen layout and interaction. Explain trade-offs before suggesting a different pattern. A timing preset is a starting point, never a requirement.

## Make the transition interruptible

- Coordinate panel geometry, label visibility, disclosure, badges and focus using a shared intent. Expansion and dismissal can have different durations. Distinguish hover intent delay from animation duration.
- Keep icons, text metrics and click targets steady when the design calls for it. Avoid scaling the text with the panel. Reveal labels once there is room and retire them before clipping on close.
- On reversal, start from the current visible position, size and opacity. Read current bounds before canceling the previous animation. Let only the latest interaction complete. A stale close callback must not remove the new panel.
- For a morph, resolve allowed content first, then measure the destination at its natural size within available space. Use one coordinate system. Group geometry reads and writes. Recheck bounds after font, content, viewport or direction changes.
- Keep outgoing content visual only and remove it on completion or cancellation. Do not leave duplicated IDs or interactive clones. Keep selection and navigation responsive even during an exit.
- Respect reduced motion and zero duration with a direct path to the final state. Complete focus, accessibility and cleanup work even if no transition event fires.

## Diagnose the expensive part

Reproduce one action with the same data, window size, build and device before and after. Compare first open with repeated use. Include the expensive page behind the sidebar. Inspect the relevant browser or platform profiler when available.

| Observation | Trace | Candidate improvement if confirmed |
| --- | --- | --- |
| Delay before movement | Event dispatch, intentional timer, module load, permission checks, render work | Separate immediate feedback from deferred content and avoid redoing menu work on every pointer event |
| Jank mid-flight | Layout, paint, compositing, component updates, frame times and long tasks | Isolate the changing region. Check for a table reflow or a chart resizing on every frame |
| Smooth but slow to use | Time until text is legible, hit target is stable and selection works | Shorten the delay or simplify the choreography |
| Gets slower each cycle | Retained nodes, observers, timers, animation handles and duplicated subscriptions | Stop tracking when hidden or detached. Release the previous context on replacement |

On the web, prefer transform and opacity for overlays when they fit. Profile necessary layout changes for push layouts. Avoid blanket layer promotion, permanent will-change, or list virtualization without evidence. If virtualizing, retain keyboard reachability and stable identity. On native UIs, inspect layout passes, recomposition and work on the UI thread.

Report the input, workload, device, metric, sample size and limitations for measured claims. A callback interval alone cannot prove a presented frame or measure hover responsiveness. When profiling is unavailable, report the visible symptom and a reproducible measurement plan.
