# Aequilibrium exclusions: design and plan

Approved in conversation on 2026-12-11.

**Goal:** see and undo Aequilibrium exclusions, also for apps that do not run now.

Today the row menu's "Exclude from Aequilibrium" is a toggle whose label never changes, it needs the
app to run, and nothing lists the exclusions.

## Approaches

- **A list under the Aequilibrium switch in Settings (chosen):** next to the switch it belongs to.
- **An Aequilibrium page:** room for thresholds, saved rules and a history; too much for one list.
- **Only a correct menu label:** smallest, but an app that does not run stays excluded for good.

## Design

- Settings > Processes shows an "Excluded apps" card below the Aequilibrium switch: image names,
  sorted without regard to case, each with a Remove button. An empty list says how to exclude an app.
- Remove acts at once (worker config) and is saved. The list also follows the row menu.
- The row menu says "Include in Aequilibrium" for an excluded app. `view::mark_excluded` marks the
  rows by the same image name the toggle acts on (`Target::process_name`).
- A change of the moderator's config wakes the worker, so the label and the restraint follow at once.
- The config edit is one function, `ModeratorConfig::set_excluded(&mut self, image: &str, excluded: bool)`,
  for both entry points.

No flag: Negotium ships features on.

## Files

| File | Change |
|---|---|
| `crates/moderator/src/config.rs` | `set_excluded` |
| `crates/app/src/controls.rs` | `set_moderator_config` wakes the worker |
| `crates/app/src/view.rs`, `worker.rs`, `bridge.rs` | `RowView::excluded`, `mark_excluded` |
| `crates/app/src/settingspage.rs`, `main.rs` | show the list, handle Remove, reuse `set_excluded` |
| `crates/app/ui/{settingspage,applist,main}.slint` | the card, the menu label, bindings |

## Tests

- `set_excluded`: no duplicates in any casing or with no `.exe`; include removes every match.
- `set_moderator_config` wakes the worker.
- `mark_excluded` marks exactly the rows whose main image is excluded, and clears the mark.
- The Settings list: sorted, empty text, Remove updates the page, the worker config and the file;
  it is found by the search; a modal disables it; long names do not push Remove out of the window.
- The menu item's label and both bindings (source checks: a native popup cannot be searched).

Exempt: the menu handler in `main.rs` (wiring), covered by `set_excluded` and a manual check.

## Out of scope

Typing an app name, editing thresholds, managing saved priority and affinity rules. The
release-on-exclude fix was in the design, but it already landed on main in #44.
