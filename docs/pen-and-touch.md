# Pen and touch, and testing without hands

Moved unchanged from CLAUDE.md (2026-12-05). Rules that must not break are summarised in CLAUDE.md; read this before you touch the area.

## Pen and touch (the laptop: HP OmniBook Ultra Flip 14)
- **A finger draws, except while the pen is near** (`IgnoreTouchNearPen`, default true,
  `Views/PenInkCanvas.cs`). Omri draws with his hand too: never go back to "only the pen draws".
  `false` = a finger always draws.
  - **"Near"** = the pen is in range over the overlay, or was less than 1 s ago. The pen is watched on
    the whole *window* with `handledEventsToo` (in-range / in-air-move / down / move = here;
    out-of-range / `StylusLeave` = gone), not on the canvas: a shape tool puts ShapeCanvas on top.
    `StylusLeave` counts because over the toolbar the out-of-range event goes to the toolbar.
  - **Each touch is judged once, at touch-down,** and keeps that verdict until lift-off.
  - **Two places make the call and must agree:** the routed stylus events (a touch marked handled =
    no stroke), and the `DynamicRenderer`, which draws live ink on WPF's pen thread BEFORE them
    (without its filter a palm leaves a trail). The pen thread can't query tablets, so touch
    digitizer ids are collected on the UI thread at load; `PenIsNear` reads only plain fields.
  - Shapes, text and select ignore a touch mouse-down while the pen is near (`IsFromTouch`). Only the
    *down* is filtered: filtering an up could leave the mouse captured.
  - Press-and-hold, flicks and tap feedback are off on the overlay (`Stylus.Set…Enabled`).
- **Out of drawing on the laptop:** Esc or the toolbar's mouse (finger taps work, the hit-layer holes).
  HP's top row is media keys, so F9 is most likely **Fn+F9** (not verified: BIOS needs admin).
- **The remote stays clickable while drawing** (`PassThroughWindowTitle`, default
  "מרכז השליטה של OBS"): a hole in the hit layer over that window (`PassThroughRect`, re-cut by the
  50 ms timer), mouse clicks let through over it (`FindWindow`, once a second), and entering draw
  mode raises it above the layer. How it was tested: OBS-dashboard CLAUDE.md.

### Testing without hands (`tools/touch-test.ps1`)
`powershell -ExecutionPolicy Bypass -File tools\touch-test.ps1 [-Steps finger,palm,laser,esc,toolbar,undo,keys]`
drives the **running** SmoothDraw: the pipe, simulated finger strokes (`InjectTouchInput`), a
simulated pen (`CreateSyntheticPointerDevice`) and keys. It checks the screen for red ink and the log
for `touch ignored`, and prints PASS/FAIL. It takes over the screen for ~40 s and presses Esc, so
**tell Omri before running it**.
- It sets the colour to red first (`color 1`) and puts the old one back. It finds the Mouse button by
  AutomationId (`BtnMouse`), never by tooltip text.
- **`undo`**: draw → undo → redo → clear → undo → Ctrl+4 + a finger drag → undo. The first stroke and
  the eraser drag are retried up to 4×.
- **`keys`**: a test window of the script's own holds the keyboard; while drawing, Ctrl+V / Ctrl+Z /
  Ctrl+Y and F11 twice must leave its text alone. It borrows the clipboard and puts it back. `esc`
  uses the same window.
- 🚨 **Never Notepad as the key target, and never type unless the script's own window is in front**
  (`Focus-TestWindow` checks `GetForegroundWindow` and gives up rather than type elsewhere). Starting
  Notepad reopened all of Omri's saved tabs and the keys went into them (2026-09-29, CHANGELOG).
  Never bring a window forward with the "hold Alt" trick (a lone Alt puts WinForms into menu mode, a
  modal loop).
- **palm and grace fail on the home PC** (the synthetic pen never registers as near there): judge
  them on the laptop.
- Quirks it works around (the script's header): until WPF's device list refreshes, injected touches
  are dropped silently (looks like an app bug; the warm-up strokes until one draws); ink over ink
  can't be counted (cleared first); long diagonal injected strokes get lost (keep them short and
  horizontal); a palm with no ink is proof only with a new `touch ignored` line; strokes stay clear
  of the OBS remote's hole.
- When editing it: `$null` to a `string` P/Invoke parameter arrives as `""` (use
  `[NullString]::Value`); `$r` and `$R` are one variable; `$home` is read-only; an exception on a
  background .NET thread kills the script. Keep it ASCII (Windows PowerShell reads a BOM-less
  `.ps1` as ANSI; the remote's Hebrew title is built from code points).

