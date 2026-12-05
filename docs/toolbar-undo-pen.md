# The toolbar, the dot, undo / redo, pen and colour

Moved unchanged from CLAUDE.md (2026-12-05). Rules that must not break are summarised in CLAUDE.md; read this before you touch the area.

## The toolbar
- **Light bar:** white, 1 px `#D6D6E0` border, radius 14, soft shadow. Dark `#3B3B46` line icons from
  **Tabler** (MIT), as WPF geometries in `Views/Icons.xaml` (source names and version at its top).
  Active tool = `#E9E8FF` pill with a `#3C34A8` icon; hover `#F0F0F5`. Order: grip · Mouse, Select ·
  Pen, Highlighter, Laser, Eraser · Arrow, Rectangle, Circle, Text · **options slot** · 5 colours ·
  Undo, Redo · Confetti (amber), Clear (bin red on hover) · ⏳ (+ 10 30 60 when open) · (board only:
  ◀ page n/m ▶) · ✕.
- **Never use emoji for toolbar icons:** WPF draws emoji in one colour (they were invisible, black on
  a dark bar).
- **⏳** (tooltip "טיימר חשיבה (F6)"): a click opens 10 · 30 · 60 **inside the bar**
  (`CountdownGroup`), never a popup (a popup is its own window: recorded, and not a hole in the hit
  layer). A pick = `StartCountdown`, exactly F6 / Shift+F6 / Ctrl+F6. The running one is lit
  (`SetCountdown`, from `CountdownHud.Ended`). It stays open until ⏳ again or the bar hides.
- **Options slot:** thickness for Pen / Arrow / Rectangle / Circle, text size for Text. Click to
  cycle. Its buttons are `Hidden`, never `Collapsed`: **the bar keeps one width** so no button slides
  under the pointer.
- **The ink colour shows everywhere:** the swatch (violet ring), a badge on Pen and on the dot. White
  and yellow get a `#D6D6E0` ring.
- **Tooltips:** name + shortcut ("Pen · Ctrl+1 (F9)"), after 700 ms. A .NET 8 tooltip stays open
  while the pointer rests on its button.
- 🎥 **Hidden from screen capture** (`OverlayService.HideFromCapture`, `WDA_EXCLUDEFROMCAPTURE`): the
  toolbar, its dot, the mode labels (`ToastWindow`) and **the tooltips**. Omri sees them; OBS,
  screenshots and screen shares don't. **Never the overlay:** its ink is what the video is for. The
  log says `Toolbar: hidden from screen capture` / `Mode label: …` at start and `Tooltip: hidden from
  screen capture` at the first tooltip, or `… FAILED`. A screenshot can never show the toolbar, so
  the only check is OBS's own frame (`GetSourceScreenshot`) compared with drawing off.
  - ⚠️ **A tooltip opens in a window of its own**, which the toolbar's exclusion does not cover. A
    class handler on `ToolTip.OpenedEvent` (App) excludes that window, makes it click-through, and
    only then fades it in (it opens at opacity 0, App.xaml's ToolTip style). **Any new popup (a
    menu, a flyout) needs the same treatment.**
- **✕ stops drawing**, exactly like the mouse button (`OnToolbarToolSelected(None)`). It must never
  quit the app (drawing would be out of reach until a restart). Quitting = the tray's "Quit" only. If
  "SmoothDraw isn't running", check it was quit from the tray, then the install gotchas below.
- **Snapshots:** the pipe's `snapshot` renders the toolbar to `%LOCALAPPDATA%\SmoothDraw\toolbar-*.png`
  (the live window, plus the dot and the bar in several states from a never-shown copy). The only
  way to look at the toolbar.

### The dot, and where the bar opens
- ⚠️ **Both machines hide the dot** (`HideToolbarWhenIdle: true`, Settings below): stopping drawing
  hides the toolbar completely; it shows while drawing, where it was last dragged. The rest of this
  section is how the dot works when it is on (code default false).
- **No hover brings the bar.** Removed 2026-10-24 at Omri's request ("annoying"). Don't bring it back.
- **Mouse button / Ctrl+0** exits drawing and the toolbar shrinks to a **42 px dot** (white, dark
  pencil, ink-colour badge). **Click the dot = pen, drag it = move it.**
- **The bar opens where the dot is:** at the dot's vertical centre, growing toward the middle of that
  screen (dot in the right half: right edges line up, else left edges), kept inside that screen's work
  area. Closing shrinks it back into the dot. **Dragging the bar moves the dot's home** by the same
  rule in reverse.
  - No visible jump: the window goes to opacity 0, swaps dot and bar, is placed only after layout
    (`BeginInvoke`, Loaded priority), then shown. It starts collapsed and invisible in XAML.
  - **Placement is Win32 pixels throughout** (`GetWindowRect`, `MonitorFromRect`, `rcWork`,
    `SetWindowPos(NOSIZE|NOZORDER|NOACTIVATE)`), which agree whatever the DPI mode. WPF's
    `Left/Top` and `SystemParameters.WorkArea` (main screen only) are not used.
  - Dot and bar each have 10 px of transparent room for the shadow (`ShadowRoom`). The hit layer's
    hole and the hover check use what you see (`VisibleScreenRect`), not the room.
  - ⚠️ **Windows' minimum window width (136 px at 100 %) applies while a window is created.** The
    `Loaded` handler runs a second size-to-content pass, which is not held to it.
  - ⚠️ **With `SizeToContent`, WPF raises `Loaded` during `Show`'s first layout, BEFORE
    `SourceInitialized`.** So the toolbar reads its handle lazily (`Hwnd`).
  - Logged: `Toolbar open: dot (…) -> bar (…) (left edges), work (…)` · `Toolbar closed: dot at (…)`
    · `Toolbar moved: bar (…) -> dot home (…)` · `Dot moved to (…)`.
- **`%APPDATA%\SmoothDraw\dot-position.json`** = the dot's home, `{"X","Y","Units":"px"}` (window
  top-left). SmoothAnnotate's old file in WPF units is read once and rewritten in pixels (logged
  `Dot position converted from WPF units`). A place on no screen (`MONITOR_DEFAULTTONULL`) =
  top-centre of the main screen.

## Undo / redo (`Services/DrawingHistory.cs`)
**Commands, not snapshots:** each step keeps the REAL strokes and elements. Laser strokes share
`DrawCanvas.Strokes` and `LaserService` holds references to them, and `_arrowPairs` is keyed by the
elements, so a copy put back would be a stranger to both. At most 100 steps; a new change empties
redo. Undo / Redo dim when there is nothing to do (`Changed`). Toolbar, Ctrl+Z / Ctrl+Y /
Ctrl+Shift+Z (while drawing), pipe `undo` / `redo`.

| What changes | One undo step | Recorded in |
|---|---|---|
| Pen stroke + its shadow | `InkAdded` (both, with indices) | `OnStrokeCollected`, after the shadow `Insert` |
| Highlighter stroke | `InkAdded` | `OnStrokeCollected` |
| Laser | never recorded (it fades) | — |
| Eraser drag (also the pen's eraser end) | `InkRemoved` per stroke, one group per drag | `StrokeErasing` (cancelled for laser strokes); the group closes on `LostMouseCapture` / `LostStylusCapture`, and on any push, undo or tool change |
| Moving / resizing selected ink | `InkTransformed` (points before / after, applied as clones) | `SelectionMoving` / `Moved`, `SelectionResizing` / `Resized` |
| Arrow (line + head), rectangle, circle | `ElementsAdded` | `OnShapeMouseUp`; a preview under 3 px (a click) is dropped |
| Text | `ElementsAdded` | `CommitActiveTextBox` |
| Pasted image | `ElementsAdded` | `PasteImageFromClipboard` |
| Dragging a shape | `ElementsMoved(dx, dy)` | mouse-up, the total from `_dragStartPoint` |
| Clear (toolbar, F10, pipe) | `Cleared` (every non-laser stroke and shape, with indices) | `ClearAllStrokes`; nothing to clear = nothing recorded |

- **Z-order:** removing goes by descending index, putting back by ascending index at
  `Math.Min(i, Count)`. Laser strokes in between can shift something by one: harmless.
- **`_arrowPairs` is never emptied**, not even by Clear, so an arrow brought back still moves as one.
- **Guards:** undo / redo do nothing mid-gesture (mouse or stylus captured) and log it; they clear the
  ink selection first; a stroke is removed only if the canvas still `Contains` it. From the toolbar
  or the pipe an open text box is finished first; the keys leave Ctrl+Z to the text box.
- **Clear with a text box open** finishes the box first (else it stays "active" and keeps the mouse).

## Pen, colour, thickness (`%APPDATA%\SmoothDraw\pen.json`)
- **Thickness** Thin / Medium / Thick = `PenSize` × 0.6 / 1 / 1.8, for the pen and the shapes'
  outline (not highlighter or laser). Medium = `PenSize`.
- **`pen.json`** (`Models/PenState.cs`, `Services/PenStateService.cs`) remembers colour, thickness and
  text size across restarts. Kept apart from `settings.json` on purpose (that file is written by
  hand only). With no pen.json yet, the colour is settings.json's `PenColor` if it is one of the five.

