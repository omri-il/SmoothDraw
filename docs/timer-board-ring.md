# The thinking timer, the board and the cursor ring

Moved unchanged from CLAUDE.md (2026-12-05). Rules that must not break are summarised in CLAUDE.md; read this before you touch the area.

## The thinking timer and the board
Both are on the REAL screen (the overlay), so OBS's Display Capture and a Zoom screen share both
show them. OBS's F8 zoom crops them like everything else.
- **The keys** (`KeyboardHookService.GlobalKey`): F6 / Shift+F6 / Ctrl+F6 / Ctrl+Shift+F6 / F5 act
  from any program, drawing or not, and are KEPT from it (F5 no longer refreshes a browser; Omri
  accepted that). With Alt they are left alone, and so is Ctrl+F5. A held key acts once (repeats
  are swallowed until key-up). The modifiers also count in their plain codes (VK_SHIFT 0x10 …):
  a key typed by a program (the pad's `press_key.py`, `keybd_event`) may come that way.
- **The pad:** page 4 of the AKP03E's "Default" profile (davinci-automation `generate_deck.py`
  `TEACH_KEYS`): ⏳ 10 / 30 / 60 · 🖊 board · ✏ drawing (F9) · 🧹 clear (Ctrl+Shift+F6, never F10:
  F10 acts only while drawing). Change those keys in both repos together.
- **The timer** (`Views/CountdownHud.cs`, in the overlay's `CountdownHost`): a dark disc, an amber
  ring from 12 o'clock that shrinks as time runs out (drawn on `CompositionTarget.Rendering`, real
  elapsed time), the seconds in the middle (m:ss from a minute up). The last 3 turn red and pop; at
  zero it flashes twice and fades (~1.1 s). **Never a sound** (it would land in the recording).
  The same length again = fades out at once; another length = starts over. Logged `Countdown 10s:
  started / done`.
  - **Where:** the place picked on the OBS remote's ⚙️ (pipe `countdown place <pos>`), saved in
    `%APPDATA%\SmoothDraw\countdown.json` (`{"place": "..."}`, `Services/CountdownPlaceService.cs`,
    written atomically), effective at once, also on a running timer. No file = settings.json's
    `CountdownPosition`, else top-right. 36 DIP from the edges, above the taskbar (work area);
    `CountdownSize` 170 DIP. The overlay moves to the cursor's screen first unless drawing or
    drawings are left on the screen. The place is NOT in settings.json on purpose (a saved
    settings.json pins every value, Settings below).
  - **Follows the OBS take:** the OBS dashboard sends `countdown pause` (frozen, disc dims to 0.45
    with a ⏸ under the number), `countdown resume` (the paused span is added to the start) and
    `countdown stop` (quick fade, no flash) when the take is paused / resumed / restarted 🔄,
    cancelled 🗑 or a part redone ↩️. Each is a no-op when there is nothing to do. While paused,
    the same length stops it and another starts it fresh. Logged `Countdown 30s: paused / …`.
- **The board** (`OverlayWindow.ToggleBoard`): a `BoardColor` (#121417) rectangle under the ink over
  the whole monitor, and the pen on. F5 again = the screen and its drawings come back, and drawing
  stops if it was off before. Stopping drawing any other way (Esc, the toolbar's mouse, F9) takes
  the board down too: the overlay is click-through then.
  - **Two surfaces:** the board's drawings and the screen's are apart, each with its own undo
    history (`Surface`, `SwapSurface`). The canvas keeps the SAME collections (history steps point
    at them); only their contents change. A text being typed is finished and a shape or drag under
    way dropped first, as Clear does; laser strokes go. Clear and undo act on the one on show.
  - **Pages:** a list of `Surface`s (`_pages`, `_page`); `_screen` holds the screen's while the board
    is up. `TurnPage(±1)`: PageDown / → / PageUp / ← while the board is up
    (`KeyboardHookService.IsBoardOn`; a text box being typed in keeps the arrows), the toolbar's
    ◀ n/m ▶ (`PageGroup`, board only, before ✕), the pipe's `page next` / `page prev`. Past the last
    = a new page, **unless the page on show is empty**. Before the first = nothing. F5 off/on opens
    on the page you left. Pages live until SmoothDraw quits. The bar grows (~113 DIP) and is pulled
    back inside the screen (`KeepInsideWorkArea`).
  - ⏳ Never checked: the board's drawings coming back on a second F5 after a real stroke.

## The cursor ring (Ctrl+Alt+H)
`Services/CursorRingService.cs`, ported from SmoothZoom's `CursorHighlightService`: the ring only,
not the zoom and not its OBS watcher. **The ring never comes on by itself.**
- **On / off:** Ctrl+Alt+H from any program (`GlobalKey`, kept from the app in front; the AKP03E's ◎
  types it, so keep that key), the tray's "Cursor ring (Ctrl+Alt+H)", the pipe's `ring toggle` /
  `ring on` / `ring off` (the OBS remote's ◎). Every reply carries `ring`. Logged `Ring on/off`.
- **What it is:** a yellow ring (`#DCFFE632`, 70 DIP, 4 thick, fill `#30FFE632`, soft glow) in a small
  topmost window that follows the mouse every 16 ms. Click-through (`WS_EX_TRANSPARENT`), never
  activated (`ShowActivated` false, `WS_EX_NOACTIVATE`). **Not** hidden from capture: OBS records it.
  Once a second it goes back on top.
- **Click ripple:** left = the ring's colour, right = red; grows 2× and fades in 350 ms. Its low-level
  mouse hook exists only while the ring is on. Injected clicks are skipped.
- **Settings:** `RingSize`, `RingThickness`, `RingColor`, `RingFill`, `ClickRipple`. Each unset =
  SmoothZoom's value in `%APPDATA%\SmoothZoom\settings.json` (`HighlightRingSize` …), else the
  defaults above (that is how the laptop has 60). The log's `Ring: size …` line says which.
- A machine still running SmoothZoom would catch Ctrl+Alt+H in both apps.

