# umbriel-layout implementation plan

## CLI contract

| Command | Behavior |
| --- | --- |
| `layout save` | Append a snapshot of all workspaces across connected monitors. |
| `layout save 1` | Append a snapshot of workspace 1 on the focused monitor. Umbriel numbers workspaces per monitor. |
| `layout save --force` | Save even when no windows are found. Without it, an empty snapshot is refused. |
| `layout restore` | Restore the most recently saved snapshot. |
| `layout restore X` | Restore the snapshot with ID X from the list. |
| `layout restore --dry-run` | Print the launches, moves, and floating change a restore would make; change nothing. Combines with `X`. |
| `layout restore --no-float` | Restore without floating the invoking window (see Invoking window). |
| `layout list` | Show snapshots newest first with stable IDs, timestamps, scopes, and window counts. |

Treat the stack as history. Restoring leaves the entry available for another login.
A workspace-only restore targets the captured workspace and leaves unrelated windows
alone. Resolve the workspace number at save time and record the monitor identity,
workspace name when available, and workspace index.

## Prior art

No existing tool targets Umbriel. Surveyed `nirinit` (Rust, niri) and
`hypr-session` (Python, Hyprland) by reading their source; neither was run.
Both are compositor-specific autosave tools. Neither keeps snapshot history,
locks the store, or reports ambiguous matches, so this project still fills a gap.

Borrow:

- Record existing window IDs before each spawn and never move them (nirinit).
- Write atomically through a temporary file with `fsync`; move a corrupt file
  aside instead of crashing (nirinit).
- Sort restore order by monitor, then workspace index, so lower workspaces are
  created first (nirinit).
- Refuse to save an empty snapshot unless forced (hypr-session).
- Clamp floating geometry to current monitor bounds (hypr-session).
- Offer `--dry-run` for restore (hypr-session).
- Report per-window results from a generator so the CLI layer owns presentation
  (hypr-session).
- Resolve launch commands from the explicit mapping first, then `.desktop` `Exec`
  (strip `%f`-style codes; never build paths from `app_id`) (both).

Avoid:

- Matching a new window by "first unseen window with the same app ID"; both tools
  can bind the wrong saved entry when two windows of one app launch together.
- Running launch commands through a shell (both do).
- Non-atomic, unlocked writes (hypr-session).
- Logging a timeout as a warning and exiting zero (nirinit).

Resolved in step 1 (see Umbriel IPC findings): Umbriel cannot move an arbitrary
window by ID, and rules are config-only, so restore follows nirinit's
spawn-then-move shape using focus.

## Design

- Use Python 3.14 and the standard library for the first version. Use a
  `src/umbriel_layout` package and register the `layout` entry point when the CLI exists.
- Model `Snapshot`, `WorkspaceSnapshot`, and `WindowSnapshot` as immutable typed
  dataclasses. Use ordered tuples for nested collections. Keep transformations as
  small functions and put state and I/O behind classes that own those boundaries.
- `UmbrielClient` owns IPC. Verify the installed Umbriel version and record
  representative responses for outputs, workspaces, and windows. Confirm which
  placement actions target a specific window and how to observe newly mapped
  windows. Use live window IDs only within the current session.
- `SnapshotStore` owns a versioned JSON history under
  `${XDG_STATE_HOME:-~/.local/state}/umbriel-layout`. Keep it private to the user.
  Lock the read-modify-write operation, allocate IDs under the lock, validate
  stored data, and atomically replace the file with a sibling temporary file.
  Preserve the last valid history on failure and report corrupt or unknown formats.
  Refuse to store an empty snapshot unless forced.
- `LayoutService` coordinates capture and restore:
  - Resolve launch commands from the explicit mapping for supported apps, then
    from the `.desktop` `Exec` entry parsed with `shlex`. Execute argument lists
    without a shell. Saved window metadata is never executable.
  - Float the invoking window before the first launch (see Invoking window).
  - Process windows sorted by monitor, then workspace index.
  - Match existing windows first and claim each window once. Before each spawn,
    record the IDs of existing windows and never move them. Wait for new windows
    within a documented deadline.
  - Yield a per-window result (`OK`, `MISSING`, `TIMEOUT`, `AMBIGUOUS`) rather than
    printing. Treat ambiguous matches, unsupported apps, and missing monitors as
    actionable diagnostics.
  - Support a dry run that reports every action and performs none.
- Keep `argparse`, rendering of results, and exit status handling in `main()`.
  Imports have no side effects. `layout list` works without a running compositor.
  Report partial restores with the affected apps and a nonzero status.

## Invoking window

`layout restore` is usually run from a terminal that is itself tiled in the layout
being rebuilt. Left alone it occupies a slot and shifts every restored window.

- Identify the invoking window by walking the process ancestry from `os.getpid()`
  and matching the `pid` field of `umbriel windows --json`. Otherwise fall back to the
  window focused at invocation. If neither is unambiguous, warn and continue
  without floating rather than float the wrong window.
- Float it once, before the first spawn, with `window-toggle-floating <id>`. It is
  a toggle, so read `floating` first and skip the step if already floating. Leave it floating and in place afterward; restoring its
  tiled state would reflow the layout behind it.
- Exclude it from matching and claiming, and never move it between workspaces or
  monitors. A saved window for the same app must not claim it.
- `--dry-run` reports that it would float the window and changes nothing.
  `--no-float` disables the step. The step is also skipped when stdin is not a
  terminal and no window can be identified, for example in a login hook.
- A failure to float is a diagnostic, not a fatal error; the restore proceeds.

## Umbriel IPC findings

Verified against `umbriel 0.1.0` in a disposable nested session (live socket
untouched) using `umbriel <query> --json`. Rerun on version bumps.

- Socket: `$UMBRIEL_SOCKET`, else `$XDG_RUNTIME_DIR/umbriel-$WAYLAND_DISPLAY.sock`.
  Prefer the CLI. Inspection commands take `--json`.
- Windows: `id` (hex string), `app_id`, `pid`, `title`, `output`, `workspace`
  (workspace ID), `floating`, `focused`, `x`/`y`/`w`/`h`, plus state flags.
- Workspaces: `id` is `<output>:<index>` (for example `WL-1:1`), with `name`,
  `index`, `output`, `named`, `window_count`, `focused_window`. Numbering is per
  output. Outputs report `name`, `config_name` (null in the nested session),
  `position`, and `logical_size`.
- `spawn` runs through a shell, returns nothing, and a new window opens focused.
  Detect it by diffing window IDs (`umbriel subscribe windows` gives full
  snapshots, no mapped event).
- By window ID: `window-focus`, `window-toggle-floating`, `window-move-to` and
  `window-move-by` (floating only). Toggling an unfocused window by ID worked.
- Focused window only: `window-move-to-workspace[-silent] <ws> [--output <out>]`,
  `window-move-to-output-*`, and size changes. A focus-then-move sequence worked.
- `[[window_rule]]` `default_workspace` placed a window on workspace 3, but rules
  live in the config and apply only at window open. Do not edit the user's config.
- No explicit set-floating action and no resize by ID.

## Restore flow

For each saved window, in order:

1. Record current window IDs, then `spawn` the argument list through the launch
   mapping (the shell form Umbriel requires is built from a quoted argument list).
2. Poll `windows` until exactly one new ID appears within the deadline. More than
   one new window with the same `app_id` is `AMBIGUOUS`.
3. Run `window-focus <id>` unless `focused-window` already reports it, then
   `window-move-to-workspace-silent <ws> --output <out>`. Re-check the window's
   `workspace` and `output` afterward; report `MISPLACED` if they differ.
4. If the saved window was floating, read the live `floating` flag and toggle only
   when it differs, then `window-move-to` with geometry clamped to the output.
   Tiled size and column are not restored in the first version.
5. Restore the user's original focus at the end.

Focus changes by the user during restore can misplace a window, which the
post-move check reports. Document this and keep the sequence short.

## Implementation order

1. Confirm the pinned Umbriel IPC in a disposable nested session. Check workspace
   identity across logins, duplicate workspace numbers across outputs, and
   window placement support: spawn-with-rules versus move-by-ID, floating a
   specific window, and identifying the invoking window by PID or focus.
   [Umbriel IPC reference](https://docs.noctalia.dev/umbriel/ipc/)
2. Implement the typed snapshot model, history store, and CLI parsing. Verify
   newest-first ordering, stable IDs, concurrent saves, invalid input,
   preservation of existing history on failed saves, and refusal of empty
   snapshots.
3. Implement capture and restore with an explicit mapping for Firefox and a
   terminal. Reuse existing windows where identity is clear. Verify repeated
   restores, duplicate windows, two same-app windows launched together, late
   arrivals, missing monitors, isolation of a workspace-only restore, `--dry-run`,
   and that the invoking terminal floats before the first spawn and stays out of
   matching.
4. Run the CLI end to end across a nested Umbriel restart. Check workspace,
   monitor, floating state, and placement using two outputs before trying it
   against a daily session.

## First version limits

Restore application windows and their workspace placement. Preserve floating
state and geometry where the installed IPC supports them, clamping restored
geometry to current monitor bounds. Exact Dwindle splits and ratios need a separate
capability check. Firefox tab state, running shell processes, and Citrix sessions
depend on their respective applications. Automatic logout hooks and login restore
are outside this first version.

## SBM standards

Follow the shared `sbm-python` and `sbm-python-tooling` skills, including the
CLI and files reference. Keep dependencies in `pyproject.toml`. Use isolated
environments for verification. Use test-owned temporary directories and fake IPC
and launch boundaries for ordinary tests. Follow `sbm-pytest` if pytest is chosen.
