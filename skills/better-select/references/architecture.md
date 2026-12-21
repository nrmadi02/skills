# Architecture and form contracts

## Choose the control before writing code

For a new field or replacement, evaluate the actual task before picking a primitive. Honor an explicit user choice while naming its concrete trade-offs. A cosmetic arrow or spacing fix alone rarely warrants replacing a native `<select>`.

| Requirement | Preferred control | Trade-offs and watch-outs |
| --- | --- | --- |
| Fixed list, single value, standard text options, mobile friendly | Native `<select>` | Built-in OS pickers, keyboard, required validation, reset, and zero JS. Closed control styles cleanly with CSS; popup styling varies across browsers. |
| Rich option rows (secondary copy, badges, avatars), custom popup chrome, or pre-commit highlight tracking | Custom select-only combobox | Reuse an installed, tested accessible primitive first (e.g., Base UI, UI SDK, Radix, React Aria, Ark UI, Headless UI). Verify the installed version and rendered DOM. Budget for focus, portals, touch, and screen-reader testing. |
| Typing to filter dozens or thousands of options | Editable combobox | Specify explicitly whether arbitrary free text is valid or values must come from the catalog. Protect text editing and IME composition. |
| Multiple values | Multi-select combobox or checkbox group | Needs discoverable toggle state, selection count, individual removal, clear action, and predictable keyboard Backspace/Delete rules. |
| 2–5 mutually exclusive choices that benefit from immediate comparison | Radio group or segmented control | Avoids hiding short lists behind an extra click. |
| Triggering commands or navigation (Edit, Delete, Export) | Button or action menu | Do not use a select or listbox for commands; keep selection and action models separate. |

Avoid rebuilding combobox keyboard and ARIA state around clickable `<div>` elements when a native `<select>` or vetted primitive already exists in the project.

## Verify the form contract

Read the actual submitted payload (`new FormData(form).getAll(name)` in HTML forms, or the form library's serialized payload) rather than trusting the displayed label.

| Scenario | Expected behavior | Common failure |
| --- | --- | --- |
| Normal submit | Sends exactly one stable value under `name` | Missing `name` drops the field; both a custom widget and a duplicate hidden input submit two values |
| Display vs value | Stable ID or code submitted regardless of locale | Localized display label is used as the value and breaks API payloads |
| Required empty | Empty placeholder option (`value=""`) blocks submit and focuses the field | Hidden input cannot participate in native required validation or receive validation focus |
| Disabled field vs disabled option | Disabled field omits its value; disabled option cannot be selected | Custom row looks muted visually but still commits on click or Enter |
| Form reset (`type="reset"`) | Restores initial default value and clears transient validation error | Controlled wrapper ignores native `reset` events and displays stale selection |
| Controlled update from parent | Reflects updated external value without firing duplicate `onChange` loops | Mirrored internal `useState` drifts from the parent prop |

Keep the form or parent state as the single owner of the committed value, and let the select primitive own open state and transient highlighting.

## Apply SOLID to actual change boundaries

Use SOLID as a diagnostic to keep select code readable and maintainable without creating ceremony for simple fields.

- **Single responsibility.** Separate option catalog mapping and async fetching from trigger/popup presentation and transient interaction state. Do not hardcode business lists inside generic UI components.
- **Open/closed.** Accept structured option data (`{ value, label, disabled?, ... }`) and small composition slots (such as custom option rendering) instead of cloning the component for each domain field.
- **Liskov substitution.** If native and custom implementations share a field interface, verify both satisfy the same `value`, `onChange`, `name`, `disabled`, `required`, `reset`, and `focus` expectations.
- **Interface segregation.** Pass an option row only its option data and visual state (`selected`, `highlighted`, `disabled`), not the entire form controller or API client.
- **Dependency inversion.** Inject loaders, formatters, or form bindings through explicit props or callbacks instead of coupling the picker to a global store or fetch client.

Prefer stable option keys over array indexes or translated labels. Avoid effects that silently rewrite user input or trigger extra submits. A simple native `<select>` can stay a few clean lines without wrapper abstractions.

```text
domain options (stable value + label + disabled)
    -> form state owns committed value, validation, and reset
    -> select control owns open state, highlight, scroll, and keyboard/ARIA
    -> trigger and option rows render from shared spacing and state tokens
```

## Handle async, dynamic, and large lists

- **Async states.** Cover loading, empty catalog, no search matches, error, and retry. Cancel or ignore stale responses with `AbortController` or request sequence IDs so slow responses never overwrite newer queries.
- **Unavailable selections.** Decide explicitly how to render a committed value that is no longer in the filtered page or has been archived: preserve its label or show a clear recovery state instead of silently clearing it.
- **Clear actions.** If clearing is supported, provide a distinct accessible button (or explicit empty option) with its own name and keyboard stop, and check how clearing interacts with `required`.
- **Large lists.** Measure render and scroll latency before adding virtualization. When virtualizing, keep stable option identity, expose accurate `aria-setsize` and `aria-posinset`, and ensure the selected row scrolls into view on reopen.
