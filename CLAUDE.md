# SmoothDraw

Transparent overlay for drawing on the screen while recording tutorials: pen, highlighter,
laser, eraser, shapes, text, pasted images, undo/redo, confetti, a stopwatch, a thinking timer,
a board and the cursor ring. WPF / .NET 8, Wacom pen and touch screen support. Omri calls it
"Smooth Draw". Runs on the home PC (where Omri records, under OBS) and the laptop; nothing runs
on the VPS.

Until 2026-09-28 it was **SmoothAnnotate**, inside the `smoothzoom` repo. SmoothZoom was retired
on 2026-10-18 and its cursor ring moved here. **History** (dated incidents, decisions, test runs,
installs): `CHANGELOG.md`, not auto-loaded; the end of it holds the text moved out of this file
on 2026-11-15.

## Repo layout
```
src/SmoothDraw/            the app (Structure below)
src/Shared/ControlPipe.cs  the control pipe; the SAME file is in the retired smoothzoom repo
deploy/                    publish.ps1 · install.ps1 · make_icons.py ("Install / update")
assets/smoothdraw.ico      drawn by deploy/make_icons.py (white pencil on a red tile)
tools/touch-test.ps1       touch / pen / undo / key checks without hands
THIRD-PARTY-NOTICES.md     Tabler Icons (MIT), the toolbar's icons
```

## Hotkeys
⚠️ **Only F9, F5, F6 and Ctrl+Alt+H act in every program. Every other key below acts only while
already drawing** (`KeyboardHookService.IsDrawing`). Caught everywhere, they hijacked ordinary
keys in other programs (Ctrl+1 switched the pen on, Ctrl+V pasted a screenshot onto the screen).

⚠️ **A key that acts while drawing is kept from the program underneath**: the key-down AND its
key-up (`_swallowUp`; Ctrl / Shift / Alt always go through). **Exception: while a text box on the
overlay is being typed in** (`IsTyping`) nothing is kept, and Ctrl+Z / Ctrl+Y / Ctrl+V belong to
the text box. The hook only decides; the work is queued with `Dispatcher.BeginInvoke`, never run
inside Windows' hook call (Esc is the exception: whether it is kept depends on its answer).

⚠️ **F8 belongs to OBS** (zoom-to-mouse, OBS-dashboard repo; swapped with F9 on 2026-10-13) and
F7 too (camera full / small): never bind them here. F9 is passed on to other programs.

| Key | Action |
|-----|--------|
| F6 | **Thinking timer, 10 s, from anywhere.** Shift+F6 = 30 s, Ctrl+F6 = 60 s, Ctrl+Shift+F6 = clear the drawings. The same length again stops it. Kept from other programs |
| F5 | **The board, from anywhere**: on (and the pen) / off. Kept from other programs; Ctrl+F5 still reaches them |
| PageDown / → , PageUp / ← | **On the board only:** next / previous page (past the last = a new page) |
| F9 | Toggle draw mode, from anywhere. Not kept from other programs |
| F10 | Clear all (undoable) |
| F11 | Laser on/off; pressed again it goes back to the mouse, never to the pen |
| Esc | Stop drawing. While typing text, the first Esc finishes the text. Kept only when it stopped something |
| F12 | Stopwatch start/pause (double-tap = reset) |
| Ctrl+Z / Ctrl+Y, Ctrl+Shift+Z | Undo / redo (never with Alt) |
| Ctrl+0 … Ctrl+8 | Mouse, Pen, Highlighter, Laser, Eraser, Arrow, Rectangle, Circle, Text |
| Ctrl+V | Paste image from clipboard |
| Ctrl+Alt+A / R / O / X | Arrow / Rectangle / Circle / Text tool |
| Ctrl+Alt+H | **The cursor ring on/off, from anywhere** (the pad's ◎ types it). Kept from other programs |
| Ctrl+Alt+T | Stopwatch show/hide |
| Ctrl+Alt+1-5 | Colours: Red, Blue, Green, White, Yellow |

## Rules that must not break (the detail is in docs/, read it before you touch the area)
**Timer, board, ring** (`docs/timer-board-ring.md`)
- The timer and the board are on the REAL screen (the overlay), so OBS Display Capture and a Zoom share show them. **The timer never makes a sound** (it would land in the recording).
- F5 / F6 / Shift+F6 / Ctrl+F6 / Ctrl+Shift+F6 act from any program and are KEPT from it (Omri accepted that F5 no longer refreshes a browser). Ctrl+F5 and Alt+key are left alone.
- The pad's page 4 keys (⏳ 10/30/60, 🖊 board, ✏ drawing, 🧹 clear = Ctrl+Shift+F6, never F10) live in davinci-automation `generate_deck.py` `TEACH_KEYS`: change them in both repos together.
- The timer's place is NOT in settings.json on purpose (`countdown.json`); the board's drawings and the screen's are two surfaces with their own undo.
- **The ring never comes on by itself.** It is NOT hidden from capture: OBS records it. The AKP03E's ◎ types Ctrl+Alt+H, so keep that key.

**Toolbar** (`docs/toolbar-undo-pen.md`)
- **No hover brings the bar.** Removed 2026-10-24 at Omri's request ("annoying"). Don't bring it back.
- **Never emoji as toolbar icons** (WPF draws them in one colour). Never a popup for ⏳ (10/30/60 open inside the bar): a popup is its own recorded window.
- 🎥 Toolbar, dot, mode labels and tooltips are hidden from screen capture (`WDA_EXCLUDEFROMCAPTURE`), **never the overlay** (its ink is the video). A tooltip opens in a window of its own: **any new popup (menu, flyout) needs the same exclusion.**
- **✕ stops drawing and must never quit the app.** Quitting = the tray's "Quit" only.
- The bar keeps one width (buttons `Hidden`, never `Collapsed`). Placement is Win32 pixels throughout; the toolbar reads its handle lazily (`Hwnd`).
- Both machines hide the dot (`HideToolbarWhenIdle: true`): drawing starts from F9.
- Undo / redo are commands, not snapshots (each step keeps the REAL strokes); `_arrowPairs` is never emptied. Pen colour, thickness and text size live in `pen.json`, apart from `settings.json` on purpose.

**Control pipe** (`docs/control-pipe.md`; also the OBS remote's ◎ ✏️ ➡️ 🔴 ↶ 🧹 row, "I want it all from there")
- Pipe `\.\pipe\SmoothDraw.control` (`src/Shared/ControlPipe.cs`, same Windows user only): one text command in, one JSON line back. Commands run on the UI thread (`OnUi`, 1.5 s, then `busy`).
- ⚠️ Never one timer across read + handle + write. `Send` runs on the thread pool (waiting on it from the UI thread deadlocks `--toggle`). Never call `WaitForPipeDrain()`.
- A `--toggle` from an SSH session (session 0) never reaches the desktop copy.

**Pen and touch** (`docs/pen-and-touch.md`)
- **A finger draws, except while the pen is near** (`IgnoreTouchNearPen`, default true). Omri draws with his hand too: never go back to "only the pen draws".
- `tools/touch-test.ps1` takes over the screen for ~40 s and presses Esc: **tell Omri before running it**. 🚨 Never Notepad as the key target, never type unless the script's own window is in front, never the "hold Alt" trick. palm and grace fail on the home PC: judge them on the laptop. Keep the script ASCII.

**Build and install** (`docs/build-and-install.md`)
- ⚠️ **Run `hostname` first**: both machines have the same `C:\Users\omrii\Projects\SmoothDraw` path but different .NET SDKs (laptop: SDK on PATH; home PC `DESKTOP-7HQM8GO`: portable SDK `E:\tools\dotnet`, a plain `dotnet restore` fails, use `E:\tools\nuget-clean.config`).
- **Merging to master deploys nothing** (no CI, no server): a machine gets a version only when someone builds and installs on it (`deploy\publish.ps1`, `deploy\install.ps1`; installed at `%LOCALAPPDATA%\Programs\SmoothDraw` on the laptop, `E:\apps\SmoothDraw` on the home PC; logon task "SmoothDraw").
- From a Claude desktop session, files an app creates under AppData land in Claude's MSIX package, not the real folder: install and write settings through a one-off scheduled task (give it `-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries`). Pushing a build over SSH: own unique upload folder, 8 MB chunks checked by SHA-256, never an inline variable in a `Remove-Item -Recurse`.
- A new unsigned build can start 20 s to 2 min late: not a block. Smart App Control is OFF on both machines: **never try to get around it** (only Omri turning it off, or a real code-signing certificate). A block = CodeIntegrity event 3077.

## Structure (`src/SmoothDraw/`)
- `App.xaml(.cs)`: entry point, tray icon, service wiring, the pipe, tooltip capture exclusion,
  taking over from SmoothAnnotate. `AppIdentity.cs`: every outside name (mutex, pipe, AppData
  folders, the old name). `GlobalUsings.cs`: WPF/WinForms type ambiguities.
- `Models/`: `AnnotationSettings` (settings POCO), `AnnotationTool` (tool enum), `InkPalette` (the 5
  colours), `PenState` (pen.json). `Native/`: `User32` / `Kernel32` P/Invoke.
- `Services/`: `KeyboardHookService` (every hotkey; what to keep from other programs),
  `DrawingHistory`, `LaserService` (fade-out), `CursorRingService`, `StopwatchService`,
  `ConfettiService`, `OverlayService` (click-through, z-order, capture exclusion), `PenStateService`,
  `CountdownPlaceService`, `SettingsService`.
- `Views/`: `OverlayWindow` (fullscreen overlay: Board + InkCanvas + ShapeCanvas + CountdownHost +
  ConfettiCanvas; the board's swap; most of the logic), `CountdownHud` (the timer), `ArrowShape`
  (shaft + head, tip on the end point), `PenInkCanvas` (ignores touch near the pen), `ToolbarWindow`
  (toolbar, dot, placement, snapshots), `ToolbarProps`, `Icons.xaml` (Tabler geometries +
  IconTemplate), `ToastWindow` (mode label).


## Key technical patterns
- **Click-through overlay:** `WS_EX_TRANSPARENT` toggled via `SetWindowLong`. The window background
  is always `Transparent`. While drawing, input is caught by `_hitLayer`, an alpha-1 (`#01000000`)
  fill at the bottom of the overlay's Grid (a layered window takes input only where pixels aren't
  fully transparent).
- **Toolbar clickable in draw mode: two mechanisms, both needed.**
  - **Holes in the hit layer** under the toolbar and the OBS remote (`UpdateHitLayer`). **This is
    what makes finger taps work:** a finger doesn't hover, so the timer never sees it coming.
  - **50 ms `DispatcherTimer`** checks `GetCursorPos` and makes the overlay click-through while over
    the toolbar (what you see, `GetScreenBounds`, +12 px) or the remote. It re-cuts the remote's hole
    when the remote moves; the toolbar's follows `LocationChanged` / `SizeChanged` / `IsVisibleChanged`.
- **Toolbar in mouse mode:** `ShowIdleToolbar()`, called by `ExitDrawMode()` (every way out of
  drawing ends there). `MinimalButton_Click` runs `DragMove()`: moved more than 4 px = a drag (place
  saved), else a click (pen). `Bar_MouseLeftButtonDown` works the same way.
- **Single-monitor overlay:** `MonitorFromPoint` + `GetMonitorInfo` puts the overlay on the cursor's
  monitor when drawing starts. **Except on the OBS remote's screen** (`DrawingMonitor`, 2026-11-19): a press
  on the remote leaves the cursor there, and that screen is not recorded, so the overlay goes to the
  main screen (else any other one). One screen, or the remote closed or minimized = the cursor's.
- **WS_EX_NOACTIVATE** on the overlay so the toolbar keeps focus.
- **Arrow pairing:** `_arrowPairs` maps Line↔Polygon so Select moves both.
- **Delegate pinning:** hook delegates are class fields so the GC never collects them.

## DPI
⚠️ **SmoothDraw runs System-DPI-aware, not per-monitor.** The csproj's `ApplicationHighDpiMode` only
feeds WinForms' startup code; a WPF app takes its DPI mode from the manifest, and `app.manifest`
declares none.
- Home PC (main screen 100 %): every Win32 call answers in main-screen pixels. The 150 % left screen
  is stretched by DWM (slightly blurry there); the main screen, where OBS records, is sharp.
- Laptop (one screen, 200 %): System-aware and per-monitor come out the same.
- The code works in either mode (Win32 pixels). Switching to PerMonitorV2 is a separate change:
  `RepositionToCurrentMonitor` converts pixels with the DPI of the screen it is leaving.

## Settings (`%APPDATA%\SmoothDraw\settings.json`)
**Both machines have one written by hand with ONE key: `{"HideToolbarWhenIdle": true}`** (since
2026-10-10; Omri doesn't want the dot on screen). A missing key keeps its code default. **A file the
app itself saved would pin every value**, so never let the app save it; edit by hand. It is read only
at start: after a change, `Start-ScheduledTask SmoothDraw` (stop it first). On the laptop write it
through a one-off scheduled task (the MSIX gotcha below).
- `HideToolbarWhenIdle` (default false = the dot). With it on, drawing starts from F9: the pad's small
  right knob press (davinci-automation CLAUDE.md surface 6), the Start menu / the pen's top button
  (`--toggle`) or F9 itself.
- `CountdownPosition` (a fallback only: `countdown.json` wins), `CountdownSize` (170), `BoardColor`
  (#121417).
- `RingSize`, `RingThickness`, `RingColor`, `RingFill`, `ClickRipple` (the cursor ring above).
- `IgnoreTouchNearPen` (default true), `PassThroughWindowTitle` (Pen and touch below).
- NOT settings: the dot's place (`dot-position.json`), the toolbar's picks (`pen.json`), the timer's
  place (`countdown.json`).
- **Taken over from SmoothAnnotate** (`App.OnStartup`): each of `settings.json` / `dot-position.json`
  that `%APPDATA%\SmoothDraw` lacks is **copied** (never moved) from `%APPDATA%\SmoothAnnotate`
  (logged `Carried over …`). A running `SmoothAnnotate.exe` is stopped at start and again 60 s later
  (logged `Stopped the old SmoothAnnotate (pid …)`). Never two drawing layers on one screen.

## Debug log
`%LOCALAPPDATA%\SmoothDraw\debug.log`, cleared on start. A touch thrown away by palm rejection logs
`touch ignored, pen near (…)`: "my finger doesn't draw" is answered there first.

## Planned (Tier 1, not yet built)
1. **Filled shapes:** Outline / Tinted / Solid fill for Rect + Circle
2. **Export PNG** (Ctrl+E): annotations to the clipboard as a transparent PNG
3. **10 colours:** add Orange, Pink, Purple, Teal, Gray

