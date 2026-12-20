# Architecture and permissions

## Trace the data before introducing a config

Pick a nested item with a real restriction. Trace its stable ID, label key, destination or action, parent, feature conditions, authorization, active matcher and badge through every surface. Include tenant or project context where it changes behavior.

Build a small comparison matrix for a disputed rule. Here is an illustrative case.

| Context | Existing decision | Expected presentation |
| --- | --- | --- |
| Workspace A, refund allowed, feature on | Allow | Same refund destination in each applicable menu |
| Workspace A, permission denied | Deny | Preserve the product's hidden or disabled behavior |
| Workspace B, permission pending | Unknown | No stale workspace A action while resolving |
| Permission allowed, feature off | Feature unavailable | Preserve the existing feature gate |
| Only child disappears | No visible children | Keep a parent with its own destination, otherwise follow the empty-group convention |

Compare equivalent inputs before merging duplicated conditions. An extra check in one renderer may encode an intentional product difference. If the policy is ambiguous, flag the discrepancy and ask the owner to resolve it.

## Refactor for the next change

Use SOLID as a diagnostic. Ask which unrelated edits currently force changes to the same block.

- **Single responsibility.** Keep data selection independent of hover timers, layout and animation. A pure selector and a thin view may be enough.
- **Open/closed.** If adding a destination requires editing three templates, reuse the existing route manifest or server menu. Introduce a small config only when it removes real duplication.
- **Substitution.** A compact renderer must preserve the actions, destinations, and permitted context of the wide renderer wherever they share a contract.
- **Interface segregation.** A leaf link needs its destination and display state. Avoid passing the entire session or drawer controller to it.
- **Dependency inversion.** Resolve access through the project's existing policy boundary. Keep framework and session lookups out of individual rows when practical.

Prefer stable identifiers over translated labels, array indexes or mutable paths. Name complicated conditions by intent. A short flat menu can stay inline. Avoid mandatory folders, class hierarchies, wrappers and parallel sources of truth.

For a duplicated menu, trace a single flow like the one below.

```text
existing routes or server menu
    -> select visible entries using current context and existing policy
    -> derive active path using the router
    -> present as inline list, compact panel or sheet
```

Keep pure group, destination, command and expandable destination distinct. Preserve link semantics, badges, order, separators, shortcut handling and user customization. Never reconstruct restricted entries from a client catalog if the server already filters the tree.

## Contextual navigation

For a transition from a project list to a project detail, trace direct entry, in-app navigation, back, forward, project switch and refresh.

- Derive the correct menu context from matched routes and scoped data. Check segment boundaries, aliases, locale prefixes and relevant query parameters. A prefix match can confuse project 1 with project 10.
- Respect the existing navigation lifecycle. In a client-routed shell, keep the shell mounted where practical and replace only the contextual region. Preserve native links, history, modified clicks and server navigation where intended.
- Scope expanded groups and scroll state to a meaningful context. Restore valid state on return. Keep the current destination distinct from the group being explored.
- Cancel or ignore stale responses. During a switch, avoid displaying the previous workspace's restricted labels, counts or actions. If the destination disappears, use the router's existing fallback and move focus to a valid target.
- For non-navigation panels, trace ownership of selection, drafts, resizing and pinning. Verify closing or changing context cannot silently discard edits.

## Access boundary

Check enforcement at the trusted operation or service as well as visibility in the UI. Hiding a link cannot authorize a request. Preserve established policy semantics including deny precedence, feature flags, workspace membership and loading states. Account for changes to identity, permissions and feature data in any cache. Keep privileged payloads out of client markup when the architecture requires it.

Compare allowed, denied and pending cases with approved fixtures. Prefer existing policy tests for direct route and action access. Report gaps separately when the approved scope only covers presentation.

Further reading for web applications is available in the [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
