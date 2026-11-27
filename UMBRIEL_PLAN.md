# Umbriel comp plan: window-targeted workspace moves (A) and spawn-to-window correlation (C)

Status: draft. Planning only; no Umbriel code has been changed. Online research pass: see section 4.
Source revision: `~/projects/umbriel` at `0f04f24` on local branch `local/citrix-window-compat`
(upstream-based `c89f677`). Line numbers below are from that checkout and shift on other
branches. Implementation must start from upstream `main`, not this branch.

## 1. Goal

`umbriel-layout` restores windows by spawning an app, finding its window, and moving it to a saved
workspace and output. Umbriel 0.1.0 makes both steps fragile:

- `window-move-to-workspace[-silent]` acts on the focused window only, so a restore must focus
  each new window first, and a user click mid-restore misplaces a window.
- `spawn` returns `{"ok":null}`, so the new window can only be found by diffing window IDs.
  Two windows from one app are then hard to tell apart.

Finish line:

- **A:** `umbriel msg window-move-to-workspace-silent <ws> [--output <out>] --window <id>` moves
  that window and leaves focus alone.
- **C:** `umbriel msg spawn <cmd>` prints an opaque launch ID, and every window that came from
  that spawn reports the same ID as `launch_id` in `umbriel windows --json`.

Both ship as separate upstream pull requests (CONTRIBUTING.md "One change per pull request").
`umbriel-layout` must keep working without them (feature detection, section 8).

## 2. Current behavior (verified)

### A: workspace moves

- Payload: `WorkspaceArg{reference, output}` at `src/config/keybind_parse.h:248`. It has no
  window field. Sibling wrappers `WindowMoveToArg{id, position}` (`keybind_parse.h:313`) and
  `WorkspaceMoveToOutputArg` (`keybind_parse.h:253`) show the existing pattern.
- Payload variant `KeybindPayload` at `keybind_parse.h:325`. Arg kinds `ActionArgKind` at
  `keybind_parse.h:374` (`Workspace` at `:379`, `WindowMoveTo` at `:399`).
- Parsing: `splitActionWords` (`keybind_parse.cpp:141`) already accepts `--window` when the
  caller passes `kFlagWindow` (`:128`). `case ActionArgKind::Workspace` in `parseActionPayload` (`:856`) at `:897` passes only
  `kFlagOutput | kFlagName`. `parseWindowMoveToWords` (`:313`) is the model for a `--window`
  parser that returns an `id` string, empty meaning "focused".
- Specs: `{"window-move-to-workspace", ...}` at `keybind_parse.cpp:581` and
  `{"window-move-to-workspace-silent", ...}` at `:588`, both `ActionArgKind::Workspace`.
- Handler: `actionWorkspace` at `src/server/actions.cpp:1615` serves `workspace-switch`,
  `window-move-to-workspace[-silent]` and the column variant. Its move branch at `:1632` (handler-table slots `actions.cpp:2277`, `:2305` to `:2307`) calls
  `placementTarget(server, {}, FocusSource::Scratchpad)`, always with an empty ID, then
  `moveViewToWorkspace(server, *view, **target, follow)`.
- `moveViewToWorkspace(Server&, View&, Workspace&, bool follow)` at `actions.cpp:216` already
  takes a `View&` and handles scratchpad members, floats, and column widths. No change needed.
- ID resolution: `placementTarget(server, id, source)` at `actions.cpp:149` returns the window
  named by `id` (its placement root for attached dialogs), else a focused window, and errors
  with `unknown window: <id>`. `clientTarget` at `:184` is the stricter sibling.
  `window-toggle-floating` (`actionToggleFloating`, `:1351`) is the working precedent.
- Typed IPC form: `IpcCommands::action` (`ipc_commands.cpp:1355`) decodes requests with
  `actionFromRequest` (`src/server/action_request.cpp:415`). `case ActionArgKind::Workspace`
  (`:263`) accepts only `{"workspace","output"}` through `workspacePayload` (`:124`), and
  `putWorkspace` (`:404`, call site `:457`) encodes it. `case ActionArgKind::WindowMoveTo`
  (`:365`) shows how a `"window"` string field is read (`fields.string("window", false, arg.id)`)
  and written (`putIfSet(request, "window", arg.id)`, `:512`). The CLI builds its request with
  `actionRequest`. Other switches over `ActionArgKind` that a new kind must extend:
  `src/scene/cheatsheet_rows.cpp:316` and `tests/unit/ipc_commands.cpp:445`.
- Docs: `docs/user/actions.md:221` and `:224`. The table strings must equal the spec strings;
  `tests/unit/docs_actions.cpp` fails when they differ. `docs/user/scratchpad.md:183` repeats the
  syntax, and `docs/user/workspaces.md:82` lists selector forms.
- Existing tests that already use `--output` with a workspace move:
  `tests/harness/checks/output/float_after_move.sh:35` and `output/hotplug_restore.sh:59`.
  This settles one of our earlier unknowns: the `--output` form is supported and tested upstream.
- Test home: `tests/harness/checks/workspace/window_move_silent.sh` (silent move keeps the
  seat where it was).

### C: spawn and windows

- `actionSpawn` (`actions.cpp:511`) calls `server.spawn(cmd, nullptr, true)`.
  `Server::spawn` (`src/server/server.cpp:1651`) creates an xdg-activation token
  (`:1673`), forks, and exports it as `XDG_ACTIVATION_TOKEN`, `DESKTOP_STARTUP_ID` and
  `UMBRIEL_LAUNCH_TOKEN` (`:1706`). It returns `void`.
- IPC replies: `IpcCommands::action` (`src/server/ipc_commands.cpp:1355`) always returns
  `{"ok":null}` on success. There is precedent for a value: `output-create` returns
  `{"ok": <name>}` (`:1379`), and the CLI prints a non-null `ok` (`src/cli/ipc_client.cpp:142`).
- Correlation exists but is private. When a window maps,
  `assignLaunchOriginFromEnvironment` (`src/server/server_events.cpp:1862`) reads
  `UMBRIEL_LAUNCH_TOKEN` from `/proc/<pid>/environ`, and the activation handler
  (`server_events.cpp:1665`) covers clients that redeem the token. Both call
  `claimLaunchOrigin` (`:1804`), which calls `View::assignLaunchOrigin` (`src/view/view.cpp:524`)
  to store `m_launchToken`.
- That field cannot be exposed as is: `consumeLaunchActivation` (`view.cpp:558`) and
  `clearLaunchPlacement(..., clearToken)` (`:578`) reset it, and tokens are destroyed on timeout
  or after the CLI's IPC call (`Server::completeIpcLaunch`, `server_events.cpp:1878`;
  `onActivationTokenDestroy`, `:1891`). It is also an activation token, which is a credential
  that lets a client request focus, so it should not appear in a listing.
- Window JSON: `windowEntry` (`ipc_commands.cpp:783`) builds each entry; `pid` is set at `:841`.
- Docs: `docs/user/ipc.md` line 39 says action replies are `{"ok": null}`. Launch behavior is
  described in `docs/design/workspace-lifecycle.md` (lines 26 to 30).

## 3. Proposed behavior and design

### A. `--window <window-id>` on `window-move-to-workspace` and `-silent`

New or changed (all existing symbols unless marked new):

| File | Change |
| --- | --- |
| `src/config/keybind_parse.h` | New `WindowMoveToWorkspaceArg{WorkspaceArg workspace; std::string id;}` (id empty = focused). New `ActionArgKind::WindowWorkspace`. Add the struct to `KeybindPayload` (`:325`). |
| `src/server/action_request.cpp` | Decode: new `case ActionArgKind::WindowWorkspace` at `:263`: `fields.only({"workspace","output","window"})`, reuse `workspacePayload`, then `fields.string("window", false, arg.id)`. Encode: `putWorkspace` plus `putIfSet(request, "window", arg.id)` for the new struct near `:457`. Without this, keybinds work but the IPC form and CLI fail. |
| `src/scene/cheatsheet_rows.cpp:316`, `tests/unit/ipc_commands.cpp:445` | Add the new kind to each exhaustive switch (cheatsheet label includes `--window` when set). |
| `src/config/keybind_parse.cpp` | New case: `splitActionWords(words, kFlagOutput \| kFlagName \| kFlagWindow)`, reuse `parseWorkspaceSelector`, fill `id` from `split->window`. Specs at `:581` and `:588` get param `<workspace> [--output <output>] [--window <window-id>]` and `ActionArgKind::WindowWorkspace`. |
| `src/server/actions.cpp` | Split the move branch out of `actionWorkspace` into `actionWindowMoveToWorkspace`, which resolves the workspace with `resolveWorkspaceSelector`, resolves the window with `placementTarget(server, id, FocusSource::Scratchpad)`, then calls `moveViewToWorkspace(..., follow)`. Point the two handler-table entries at it (table `kActionHandlers` at `:2255`; the slots at `:2277` and `:2305` to `:2307` all hold `&actionWorkspace`, so confirm which slot each `KeybindAction` owns before editing). |
| `docs/user/actions.md` (`:221`, `:224`), `docs/user/scratchpad.md:183` | New syntax and one sentence on `--window`. |
| `tests/unit/` (action registry and keybind parse tests), `tests/harness/checks/workspace/window_move_silent.sh` | New cases, section 6. |

Pseudocode of the new handler:

```
actionWindowMoveToWorkspace(server, bind, error):
    arg = payloadIf<WindowMoveToWorkspaceArg>(bind)        # reject if absent
    target = resolveWorkspaceSelector(server, arg.workspace)
    if !target: return reject(error, target.error())
    follow = bind.action == WindowMoveToWorkspace
    if arg.id is empty:
        view = existing focused-window path (scratchpad focus, then Recent)   # unchanged
        if view is null: return true   # same no-op rules as today
    else:
        resolved = placementTarget(server, arg.id, FocusSource::Scratchpad)
        if !resolved: return reject(error, resolved.error())   # "unknown window: <id>"
        view = *resolved
    moveViewToWorkspace(server, *view, **target, follow)
    return true
```

Rules:

- With `--window`, a plain (non-silent) move still follows: it activates the target workspace and
  focuses the moved window, which matches what the same action does to the focused window today.
- An unknown or unmapped ID returns `{"err":"unknown window: <id>"}` and changes nothing.
- A scratchpad member moves out of its pad, as `moveViewToWorkspace` already does.
- `--window` is rejected on `workspace-switch` and `column-move-to-workspace`; they keep
  `ActionArgKind::Workspace`.
- The `-next` and `-previous` variants do not get `--window` in this change (no restore need;
  would double the diff).

### C. Spawn returns a launch ID; windows report it

Use an opaque compositor-generated ID, not the activation token, so no credential is exposed.

| File | Change |
| --- | --- |
| `src/server/server.h:361`, `server.cpp:1651` | `Server::spawn` returns `std::string` (the launch ID, empty when no token was made). Generate the ID as a short counter-based string ("l1", "l2", ...). Callers that ignore it (`actionSpawn`) are unchanged. |
| `src/server/server.h:739` `ActivationTokenWatch`, `server.cpp` | New `std::string launchId`, set at token creation. |
| `src/view/view.h:1028`, `src/view/view.cpp` | New persistent `std::string m_launchId` with `setLaunchId` and `launchId()`. `clearLaunchPlacement` (`view.cpp:578`) and `consumeLaunchActivation` (`:558`) leave it alone. |
| `src/server/server_events.cpp:1862` `assignLaunchOriginFromEnvironment` and the activation handler at `:1665` | Call a new `view.setLaunchId(watch->launchId)` as soon as a compositor-issued token matches the view, before and independent of `claimLaunchOrigin` (`:1804`). `claimLaunchOrigin` returns early when the watch is already claimed or has no launch workspace, and `View::assignLaunchOrigin` (`view.cpp:524`) returns early for a window that has mapped; neither should decide whether the window gets an ID. |
| `src/server/ipc_commands.cpp:1355` `IpcCommands::action` | For `KeybindAction::Spawn`, return `{"ok": <launch id>}` when non-empty. Read it through a small `Server` accessor after `executeAction`; the event loop is single threaded, which `Server::spawn` already relies on. |
| `src/server/ipc_commands.cpp:841` `windowEntry` | `entry["launch_id"] = view.launchId();` empty string when the window did not come from a spawn. |
| `docs/user/ipc.md` (line 39 and the windows field list), `docs/user/actions.md:37`, `docs/design/workspace-lifecycle.md` | Document the reply, the field, and its best-effort guarantee. |

Pseudocode:

```
spawn(command, withActivationToken):
    token = create activation token; watch.launchId = nextLaunchId()
    fork/exec as today (env unchanged)
    return watch.launchId

onWindowMapped(view):                           # both existing paths
    token = token from /proc environ or xdg_activation_v1 activate
    if token is compositor-issued:
        view.setLaunchId(watch.launchId)        # new; always, even when a rule overrides placement
    claimLaunchOrigin(view, token)              # unchanged; placement only

ipc action "spawn <cmd>":
    executeAction(bind)
    return ok(server.lastLaunchId()) if not empty else ok(null)
```

A window that a `default_workspace` or `default_output` rule places still gets its ID, because
the ID is set when the token matches, not when launch placement is assigned
(the map path computes `launchRuleOverride` at `src/view/view_lifecycle.cpp:276` and uses it at `:412` to `:425`, and
may clear the token; the ID field is separate). Every window whose process carries the token, or
that redeems it, while the token lives gets the same ID, so a spawn that opens two windows labels
both.

Known gap from the vault: the nixos-config plan
`Projects/nixos-fjlbvl3ofc/Plans/2026-11-27-plan-firefox-workspace-routing.md` records that an
Umbriel `spawn` activation token "did not fix the tested Firefox remote-launch path". A launch
that hands the URL to an already running Firefox may therefore get no `launch_id`. The first
implementation should test Firefox and ghostty explicitly, and `umbriel-layout` must keep the
window-ID diff as its fallback.

Guarantee (to be documented): best effort. A window gets a `launch_id` only when it is claimed
through the activation token, directly or through `UMBRIEL_LAUNCH_TOKEN` in its process
environment. Clients that drop the environment (some containers, Flatpak) and windows that are
not first toplevels of the launch get none. Callers fall back to diffing window IDs.

Behavior change to flag for review: `umbriel msg spawn foot` now prints the launch ID, because the
CLI prints any non-null `ok`. That is a small visible change to a documented reply
(`ipc.md:39`). The repo forbids compatibility shims, so we document it rather than hide it.

## 4. Online research and revisions

A research pass compared niri, Hyprland, sway and the xdg-activation protocol. It read primary
sources (niri-ipc source, Hyprland wiki, sway man pages and source, the protocol page, wlroots
source). Items marked UNVERIFIED were not confirmed.

### A: how others target a window by ID

| Compositor | Syntax | Source |
| --- | --- | --- |
| niri | `move-window-to-workspace --window-id <id> --focus <true\|false> <ws>`. The workspace stays positional. Other niri actions use `--id`, so niri is not uniform. No `--output` flag. | `niri-ipc/src/lib.rs` in the niri repo |
| Hyprland | `movetoworkspacesilent <ws>,address:0x...`; the grammar also lists `pid:` | Hyprland wiki, Dispatchers page |
| sway | Criteria prefix: `[con_id=N] move container to workspace <ws>` | `sway.5.scd` |

Revision: none. Umbriel already uses `--window <window-id>` for `window-move-to`,
`window-move-by` and `window-toggle-floating`, and a trailing optional flag with a positional
workspace matches niri's shape. Staying consistent inside Umbriel matters more than copying
niri's name. Umbriel's `--output` on the same action stays, and is a point in its favor.

### C: how others tie a launch to a window

- No surveyed compositor returns a window ID or token from spawn. niri `Spawn`/`SpawnSh`,
  Hyprland `exec` and sway `exec` return nothing about the new window. Clients correlate by
  events, `pid` and `app_id`. Exposing a launch ID from spawn would be new. That makes a
  maintainer discussion more important, and it could be declined.
- sway is the closest precedent and keeps it internal. `launcher_ctx_create()` stores a context
  in the wlroots token's `data`; `launcher_ctx_find_pid()` matches by PID, walking parent
  PIDs through `/proc/<pid>/stat`; `launcher_ctx_consume()` removes the context when a view
  takes it, so no second window matches. The context also records the launch workspace.
  Umbriel's `ActivationTokenWatch` and `claimLaunchOrigin` already play the same roles.
- Hyprland records the PID of the process `exec` starts and matches on that.
- wlroots tokens are single use, expire after a default 30 s (`token_timeout_msec`) and are
  destroyed on use or expiry, so their `data` is lost. The protocol also says tokens may be
  ineffective and gives the activating client no way to learn that. This supports the design
  already in section 3: copy the launch ID onto the `View` when the token is claimed, and never
  read it from the token afterward.
- Clients that ignore the variable, and launchers that fork or re-exec, lose the token. That is
  why sway also walks PID ancestry. Umbriel's `assignLaunchOriginFromEnvironment` reads the
  token from `/proc/<pid>/environ` for the same reason. Flatpak and portal launches: UNVERIFIED.

Alternative considered and rejected: return the forked child's PID from spawn and let clients
match `windows --json` `pid`. `spawn` runs through a shell and many launchers fork, so the
window's PID is rarely the child's PID. Clients would have to walk ancestry as sway does, which
pushes compositor work into every client.

Not researched: River, Wayfire, labwc, COSMIC. No source found on naming guidance for IPC
window-targeting flags.

## 5. API review (SBM)

Priority order: maintainable, then beautiful, then simple.

**A.** Typical call:

```sh
umbriel msg window-move-to-workspace-silent 2 --output DP-2 --window "$id"
```

- Discoverable: it is the same flag `window-move-to`, `window-move-by` and
  `window-toggle-floating` already take, and it shows in `umbriel msg --help`.
- Result and failure are visible: `{"ok":null}`, or `{"err":"unknown window: <id>"}`.
- Realistic extension: `--window` on the `-next`/`-previous` forms, and on
  `window-move-to-output-*` if a named-output action ever exists. The parser change is the same.
- Ownership stays where it is: parsing in `keybind_parse`, resolution in `placementTarget`, move
  mechanics in `moveViewToWorkspace`. No new concept; one new payload struct that mirrors
  `WindowMoveToArg`.

**C.** Typical call:

```sh
id=$(umbriel msg spawn foot | jq -r .)        # prints "l7"
umbriel windows --json | jq -r --arg id "$id" '.[] | select(.launch_id == $id) | .id'
```

- The ID is opaque and owned by the compositor. The activation token stays internal.
- The realistic extension is spawn-time placement (`spawn --workspace X --output Y`), which could
  accept the same launch record. We do not build it now; there is no second concrete use yet.
- Decision needed from maintainers: whether to print the ID for plain `spawn` (changes CLI output)
  or add a separate action. We prefer the existing action, matching `output-create`.

## 6. Verification

Test owners and expected results:

| Behavior | Test | Expected |
| --- | --- | --- |
| Parser accepts `--window` on both actions, rejects it elsewhere | New unit test beside `tests/unit/action_registry.cpp` | `window-move-to-workspace 2 --window x` parses; `workspace-switch 2 --window x` is rejected; repeated or valueless `--window` rejected |
| Docs and spec agree | `tests/unit/docs_actions.cpp` | Passes with the new param string |
| Move a non-focused window silently | Extend `harness/checks/workspace/window_move_silent.sh` | Window lands on the target workspace; focused window and active workspace unchanged |
| Move with `--output` | Same check, second headless output | Window lands on the right output |
| Plain move by ID follows | Same check | Target workspace active and window focused |
| Unknown ID | Same check | `err` containing `unknown window`; no window moved |
| Scratchpad member by ID | Same check or `scratchpad/` | Leaves the pad, lands on the workspace |
| `spawn` returns an ID | New check under `harness/checks/workspace/` | Reply is a non-empty string; `launch_id` appears on exactly one new window |
| Two same-app spawns | Same check | Distinct IDs map to distinct windows, in both spawn orders |
| Window placed by a `default_workspace` rule | Same check with a rule in the harness config | `launch_id` is still set |
| Typed IPC request for A | `tests/unit/ipc_commands.cpp` | `{"cmd":"action","action":"window-move-to-workspace-silent","workspace":2,"output":"X","window":"<id>"}` decodes and round-trips through `actionRequest`; `workspace-switch` with `window` is rejected with the field named |
| Window ignores the token | Same check | `launch_id` is `""`; nothing crashes |
| ID survives token expiry | Same check, wait past the token timeout | Window still reports its `launch_id` |

Run with `just test` and `just check workspace`. Whether the build and harness run inside the
Claude Code sandbox is untested; plan to run them outside it with the user's approval.

## 7. Implementation sequence

1. Create a worktree from upstream `main` for A. Confirm the baseline builds and
   `just check workspace` passes before editing. (Worktree creation touches `.git/worktrees`,
   which the sandbox makes read-only.)
2. Implement A (parser, handler split, docs, tests). One pull request. Ask on Discord first, as
   SCOPE.md asks for anything beyond a small fix; A is small and on the in-scope list.
3. After A merges or is accepted in principle, start C from a fresh branch. Ask on Discord about
   the spawn reply shape before writing it.
4. Implement C (watch field, view field, accessor, IPC reply, windows field, docs, tests). One
   pull request.
5. In `umbriel-layout`, add feature detection and use the new calls where present (section 8).

Dependencies: A and C are independent. C needs the decision in section 5 first.

## 8. Effect on umbriel-layout

- Detect A: `umbriel msg --help` lists `--window` on `window-move-to-workspace`. If present, skip
  the focus step; otherwise use the focus-then-move flow in `PLAN.md`.
- Detect C: a `spawn` reply that is a string, and `launch_id` in the window listing. If present,
  match each spawned window by `launch_id` and drop the `AMBIGUOUS` case for those windows;
  otherwise diff window IDs.
- `RESEARCH.md` section 3 listed the `--output` plus workspace form as unverified. Upstream
  harness checks already use it, so mark it verified-by-upstream and still test it once on the
  nested session.

## 9. Assumptions and open decisions

- Maintainers accept A as an in-scope refinement. Unconfirmed until we ask.
- Maintainers accept a non-null `spawn` reply. Unconfirmed.
- The handler table slot for the two actions, and whether any other code reads `WorkspaceArg`
  for them, must be checked at implementation time.
- `launch_id` persistence for the view's lifetime is cheap but adds state; confirm no objection.
- Returning the ID: either a `Server` accessor for the last launch ID read after `executeAction`
  (new mutable state, safe only because the loop is single threaded), or special-casing spawn in
  `IpcCommands::action` and returning `Server::spawn`'s value directly. Prefer the special case;
  let maintainers choose.
- wlroots token facts (single use, 30 s default) came from a possibly stale GitHub mirror and are
  secondary. The design relies on Umbriel's own token code (`ActivationTokenWatch`,
  `completeIpcLaunch`, `onActivationTokenDestroy`) as the authority.
- The exact build and test commands need a first run to confirm they work here.
