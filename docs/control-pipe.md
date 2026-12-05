# Control from other programs (OBS remote, Start menu, pen button, tests)

Moved unchanged from CLAUDE.md (2026-12-05). Rules that must not break are summarised in CLAUDE.md; read this before you touch the area.

## Control from other programs (OBS remote, Start menu, pen button, tests)
**The OBS dashboard's remote drives this app** (Omri: "I want it all from there"). Its row ◎ ring ·
✏️ pen · ➡️ arrow · 🔴 laser · ↶ undo · 🧹 clear goes through OBS-dashboard's `smooth.py` (`ring
toggle`, `tool pen|arrow|laser|none`, `undo`, `clear`), also from his phone over Tailscale. An old
SmoothDraw answers `tool …` with `unknown command`, shown as "SmoothDraw needs an update". While
drawing, clicks pass through to the remote window (`PassThroughWindowTitle`).

A **named pipe** (`src/Shared/ControlPipe.cs`, linked into the csproj): one text command in, one JSON
line back, every reply carrying the app's state. Same Windows user only
(`PipeOptions.CurrentUserOnly`). 4 instances, so a few callers at once never see "pipe busy".

- **Pipe:** `\\.\pipe\SmoothDraw.control`.
- **Commands:** `status` · `draw toggle` · `draw off` · `laser toggle` · `clear` · `undo` · `redo` ·
  `color <1-5>` · `snapshot` · `dot <x> <y>` · `board toggle` · `page next` · `page prev` ·
  `countdown <1-600>` · `countdown place <pos>` · `countdown pause` · `countdown resume` ·
  `countdown stop` · `tool <name>` · `ring toggle` · `ring on` · `ring off`.
- **Reply:** `{ok, drawing, tool, color, thickness, undo, redo, board, page, pages, countdown,
  countdown_paused, countdown_place, ring, files}`.
- Reply fields: `undo` / `redo` = steps available; `page` = the board's page on show (0 = no board),
  `pages` = how many; `countdown` = its seconds (0 = none); `countdown_paused` / `ring` = true/false;
  `countdown_place` = where the timer shows; `files` = what `snapshot` wrote, or where `dot` put it.
- `countdown place` takes `top-right` `top-center` `top-left` `bottom-right` `bottom-center`
  `bottom-left` `center`; anything else = `{ok:false, error}`.
- **`draw toggle` is on/off, not F9's cycle:** pen ↔ mouse; from the laser it goes to the pen
  (`ToggleDrawOnOff`). **`laser toggle` = F11** (`ToggleLaser`).
- **`tool <name>`** (`none` `pen` `highlighter` `laser` `eraser` `arrow` `rectangle` `circle` `text`)
  = that toolbar button or Ctrl+0-8 (`SelectToolByNumber`), drawing on; `tool none` = the mouse.
  Lower-case only; else `unknown command`. The reply's `tool` is the enum name (`Arrow`).
- **`color <n>`** sets and remembers the ink colour. **`dot <x> <y>`** = a new dot home in Win32
  pixels, kept inside that screen's work area (for tests).
- Commands run on the UI thread through `ControlPipeServer.OnUi`, which gives up after 1.5 s and
  replies `busy`. The reply is always written, with its own timer.
  ⚠️ **Never one timer across read + handle + write:** a slow UI moment cancels the write and the
  caller gets an EMPTY reply.
- ⚠️ **`ControlPipeServer.Send` runs on the thread pool** (`Task.Run`). Waiting on the async pipe calls
  from the UI thread (the second launch's `OnStartup`) deadlocks: `--toggle` would hang forever.
- ⚠️ **The server never calls `WaitForPipeDrain()`** (it blocks with no timeout; a caller that never
  reads would hold an instance for good). After replying it waits at most 2 s for the hang-up
  (`WaitForHangUpAsync`).
- A `--toggle` launched from an SSH session (session 0) never reaches the desktop copy. A real tap or
  an Interactive scheduled task works. Python's plain `open()` on the pipe works from SSH.
- Warm replies take 1–6 ms; the first calls after a start up to ~1 s, so a caller should wait 1.5 s.
- **Command-line flags:** `--toggle`: running = send `draw toggle` and exit quietly, else start and
  switch on (the Start-menu entry and the pen's top button run this). `--autostart`: running = exit
  quietly (the logon task). A plain second launch shows the "already running" box.

