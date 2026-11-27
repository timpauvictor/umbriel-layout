# Research notes

Findings gathered before implementation. `PLAN.md` holds the decisions; this file
holds the evidence behind them. Date: 2026-11-27. Umbriel version: 0.1.0.

## 1. Does this already exist?

No tool targets Umbriel. Similar tools exist for other compositors, all compositor-specific:

| Tool | Compositor | Language | Notes |
| --- | --- | --- | --- |
| [nirinit](https://github.com/amaanq/nirinit) | niri | Rust | Daemon. Restores once at startup, rewrites one `session.json` every 300 s. No history. |
| [hypr-session](https://github.com/krishiv2489/hypr-session) | Hyprland | Python | Named profiles, backups (last 10), `--workspaces`, `--exclude`, `--dry-run`, optional daemon. |
| hyprsession, hyprdrover | Hyprland | Rust / other | Same idea; not read. |
| linux-window-session-manager, xsession-manager | X11 | JS / Python | Not useful on native Wayland. |

Upstream: Wayland has `xdg_session_management_v1` (Wayland Protocols 1.45). Each
compositor must implement it. Whether Umbriel does is unknown. GNOME and KDE are
working on native session restore. Search result pages were not opened; only
snippets were read.

Only nirinit and hypr-session were cloned (to the untracked, locally excluded
`ref/` directory) and read. Neither was run.

### nirinit

- `save_session` writes atomically: temp file, `sync_all`, `rename`, with a fallback
  for bind-mounted files. A corrupt session file is moved aside to `.corrupt`.
- Restore sorts windows by `(output, workspace index)`, spawns each with
  `SpawnSh`, polls every 250 ms for up to 5 s, and takes the first window with the
  same `app_id` whose ID was not present before the spawn.
- Records existing window IDs before each spawn and never moves them.
- Launch command: config map `app_id` to command, else `.desktop` `Exec` (strips
  `%f`-style codes, matches by desktop ID then `StartupWMClass`, never builds a
  path from `app_id`), else the `app_id` itself. Run through a shell.
- Timeout is a log warning, exit status stays zero. No locking, no IDs, no scoping.

### hypr-session

- Launches with Hyprland window rules (`workspace N silent; float; move; size`) in
  one `exec` dispatch, then verifies and corrects placement afterward.
- Matches a new window by class before/after set difference and takes
  `list(new)[0]`.
- Command resolution: `/proc/<pid>/exe`, then `.desktop` files, then a bundled class
  map, then a sanitized class name. Appends a working-directory flag for terminals.
- Refuses to save an empty session. Clamps floating geometry to monitor bounds.
  Restores window groups. Yields `(window, status)` from a generator.
- `save_session` copies a backup then calls `path.write_text`, which is not atomic
  and not locked.

### Borrow / avoid

Borrow: pre-spawn ID snapshot, atomic write with fsync, corrupt-file handling, sort
by monitor then workspace, empty-save refusal, geometry clamping, `--dry-run`,
generator of per-window results, `.desktop` fallback.

Avoid: first-unseen-window matching, shell execution of launch commands,
unlocked non-atomic writes, timeouts that exit zero.

## 2. Umbriel IPC

Sources: `docs.noctalia.dev/umbriel/` pages (ipc, actions, workspaces,
window-rules, window-rules-placement, window-states, getting-started) and live
tests in a disposable nested session.

### Connection

- CLI `umbriel`; inspection commands take `--json` (or `-j`). `umbriel msg <action>
  [args]` sends actions. `umbriel msg --help` lists them.
- Socket: `$UMBRIEL_SOCKET`, else `$XDG_RUNTIME_DIR/umbriel-$WAYLAND_DISPLAY.sock`.
  One JSON object per line; replies `{"ok": ...}` or `{"err": "..."}`.
- Events: `umbriel subscribe windows,workspaces` prints a full snapshot on subscribe
  and on every change (at most one per 16 ms). There is no per-window "mapped" event.

### Sample responses (nested session, trimmed)

Output:

```json
{"name":"WL-1","config_name":null,"enabled":true,"focused":true,
 "active_workspace":"WL-1:1","position":{"x":0,"y":0},
 "logical_size":{"width":846,"height":666},"scale":1.0,
 "usable_area":{"x":0,"y":0,"width":846,"height":666}}
```

Workspace:

```json
{"id":"WL-1:1","index":1,"name":"1","named":false,"output":"WL-1",
 "layout":"scrolling","window_count":2,"focused_window":"e0387e20...",
 "active":true,"focused":true,"occupied":true,"urgent":false,"previous":false}
```

Window:

```json
{"id":"e0387e20ee15ae009d6fbf46c22bdafa","app_id":"com.mitchellh.ghostty",
 "pid":25723,"title":"/t/nest","output":"WL-1","workspace":"WL-1:1",
 "floating":false,"focused":true,"fullscreen":false,"maximized":false,
 "pinned":false,"scratchpad":"","parent":"","column":1,"row":0,
 "x":36,"y":10,"w":800,"h":646,"xwayland":false}
```

### Actions by window ID

Works with an ID: `window-focus`, `window-toggle-floating [<id>]`,
`window-move-to <anchor> <x> <y> --window <id>`,
`window-move-by <dx> <dy> --window <id>` (floating only), `window-close`,
`window-kill`, `window-minimize`.

Focused window only (no ID): `window-move-to-workspace[-silent] <ws> [--output <out>]`,
`window-move-to-output-{next,previous,left,right,up,down}`, scratchpad moves,
pin, fullscreen, maximize, all size and extent changes.

Missing: set-floating to a value (toggle only), resize by ID, a spawn that returns a
window ID, a window-mapped event, rule changes through IPC.

### Live test results

Run 1 (nested session, empty config): two `ghostty` spawns appeared as two windows
with distinct IDs and PIDs. The newest was focused.

Run 2 (nested session, one `[[window_rule]]`):

| Test | Result |
| --- | --- |
| `window-toggle-floating <id>` on an unfocused window | Floated it; geometry became `2,18`. |
| `window-focus <id>` then `window-move-to-workspace-silent 2` | Window moved to `WL-1:2`. |
| `window-move-to top_left 20 30 --window <id>` | Floating window moved to `20,30`. |
| Rule `default_workspace = 3` for `^org.example.ruled$` | Window opened on `WL-1:3`. |
| `umbriel output-create V-2 800x600@60` | Second output appeared with workspaces `V-2:1`, `V-2:2`. |
| `window-move-to-output-next` on the focused window | Moved to `V-2:1`, resized to fit. |
| `workspace-switch 1 --output V-2` | Activated `V-2:1`. |

The live session socket's modification time was unchanged before and after both runs.

### Workspaces

Numbering is per output; bare digits are a one-based position. Workspace `id` is
`<output>:<index>` for unnamed workspaces; key on `id`, not `index`. Named workspaces
use `named: true`; selectors match names exactly and case-sensitively. Outputs have
`config_name` as a monitor identity, null in the nested session, so real values
need checking on hardware.

### Window rules

Config only, as `[[window_rule]]` with `match.app_id`, `match.title`,
`match.xdg_tag` and others. Placement keys (`default_workspace`, `default_output`,
`default_floating`, `default_floating_size_px`, `default_position`) apply once, at
window open. `config-reload` reloads the file; `umbriel config set` overrides
values at runtime, but whether it reaches rules is undocumented. No `pid` match.

### Nested session

`umbriel -c <config>` run inside another Wayland session creates a nested
compositor and its own socket (`umbriel-wayland-1.sock`). In practice:

- The Claude Code sandbox blocks both the live socket and connecting to the host
  Wayland display, so nested runs need the sandbox disabled.
- Unset `UMBRIEL_SOCKET` before starting, or the nested instance may try to use the
  live socket path. Export the nested path only for client commands.
- `-c /dev/null` is rejected ("not a regular file"); use an empty file.

## 3. Still unverified

- `window-move-to-workspace-silent <ws> --output <out>` with both arguments.
- Named workspaces: ID format and creation on move.
- Real `config_name` values and output names on the user's hardware.
- Behavior when the user changes focus during restore.
- `xdg_session_management_v1` support in Umbriel.
- Whether `umbriel config set` can reach window rules.
- Whether a spawned window always opens focused when another output has focus.

## 4. Extending Umbriel ourselves

Source: `~/projects/umbriel` (MIT, C++23, wlroots 0.20; about 149k lines, 1,600+
commits). The checkout is on local branch `local/citrix-window-compat` with the
user's own commits on top of upstream `main`. Read only; nothing was changed or built.

### Upstream rules that matter

- `SCOPE.md` lists "IPC actions and inspection output for state it already tracks"
  as in scope, and "refinement of surfaces that already exist". A window-ID argument
  on an existing action fits. A new feature that rules or `umbriel msg` can already
  express does not. Large or invasive PRs must be agreed first, on Discord.
- `CONTRIBUTING.md`: one change per PR; no compat shims; user docs
  (`docs/user/ipc.md`, `docs/user/actions.md`) updated in the same change;
  harness checks under `tests/harness/checks/` run with `just check`; keep the
  event loop single-threaded; match noctalia's style.

### How the IPC is built

- Actions are parsed in `src/config/keybind_parse.cpp`. `splitActionWords` already
  knows a `--window` flag (`kFlagWindow`), allowed per action.
- Handlers live in `src/server/actions.cpp`. `placementTarget(server, id, source)`
  resolves a window ID, or falls back to the focused window. `window-move-to`,
  `window-move-by` and `window-toggle-floating` already use it.
- `window-move-to-workspace[-silent]` (`actionWorkspace`, around line 1632) ignores
  any ID: it calls `placementTarget(server, {}, ...)` and then
  `moveViewToWorkspace(server, *view, **target, follow)`. That function already
  takes a `View&`, so the mechanism exists.
- `WorkspaceArg` (`keybind_parse.h`) holds a reference and an output. It has no
  window field.
- `spawn` goes through `Server::spawn(..., withActivationToken=true)`. It creates an
  xdg-activation token and exports it to the child as `UMBRIEL_LAUNCH_TOKEN`,
  `XDG_ACTIVATION_TOKEN` and `DESKTOP_STARTUP_ID`. When a window maps,
  `assignLaunchOriginFromEnvironment` reads the token from the window process and
  `claimLaunchOrigin` ties the view to it. `View` keeps `m_launchToken`. So the
  compositor already knows which spawn produced which window; it just does not
  expose it.

### Candidate changes

| # | Change | Why it helps | Size | Risk |
| --- | --- | --- | --- | --- |
| A | `--window <id>` on `window-move-to-workspace` and `-silent` | Removes the focus-then-move step and the misplacement race | Small: add `windowId` to `WorkspaceArg`, allow `kFlagWindow` in its parser, pass the ID to `placementTarget`, update the spec table, docs and one harness check | Low. Mirrors `window-move-to`. Need to decide what "follow" means for a non-focused window. |
| B | `--window <id>` on `window-move-to-output-*` | Not needed: `--output` on A covers cross-monitor moves | Small to medium | Skip |
| C | Tie a spawn to its window: `windows --json` gains `launch_token`, and `spawn` over IPC returns the token | Replaces ID diffing and the `AMBIGUOUS` case for two same-app windows | Medium | Medium. Reply shape for `spawn` changes from `{"ok":null}`. Must check how long the token and `m_launchToken` live: `completeIpcLaunch` and `onActivationTokenDestroy` can destroy tokens, and `clearLaunchPlacement(..., clearToken)` clears it. |
| D | Explicit `window-set-floating <bool> [--window]` | Avoids read-then-toggle | Small | Low value; toggle works with a state read |
| E | `spawn --workspace X --output Y` using the existing launch-origin placement | Removes the focus dance and the race entirely | Medium | Higher. New spawn surface; maintainers may say rules plus `umbriel msg` already cover it. Discuss first. |
| F | Resize by ID | Restores tiled sizes | Medium to large | Needs layout work; out of scope for the first version |

### Recommendation

Do A first, as a single small PR. Then ask on Discord about C (and E as the
alternative) before writing it. Keep `umbriel-layout` working without either: the
focus-and-move flow in `PLAN.md` stays as the fallback, selected by feature
detection (`umbriel msg --help` lists `--window` on the action).

### Practical notes

- Work in a separate worktree or branch based on upstream `main`, not on
  `local/citrix-window-compat`, so upstream PRs stay clean.
- Build and test: `just configure`, `just check <fragment>`, `just test`, or
  `nix develop`. Whether the build works in the Claude Code sandbox is untested.
- Open questions: does `moveViewToWorkspace` behave for a non-focused, floating or
  scratchpad window; what the harness for `workspace` checks looks like; whether
  maintainers want A split into workspace and output PRs.
