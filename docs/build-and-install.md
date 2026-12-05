# Build, run, install and update

Moved unchanged from CLAUDE.md (2026-12-05). Rules that must not break are summarised in CLAUDE.md; read this before you touch the area.

## Build & run
⚠️ **Run `hostname` first.** Both machines have the same `C:\Users\omrii\Projects\SmoothDraw` path
but different .NET SDKs (a session once took the home PC for the laptop and installed into the wrong
folder).
- **Laptop:** .NET 8 SDK 8.0.425 in `C:\Program Files\dotnet`, on PATH.
- **Home PC (DESKTOP-7HQM8GO):** `C:\Program Files\dotnet` is only the runtime. The SDK is portable at
  `E:\tools\dotnet` (8.0.425, not on PATH, nothing on the full C:).

```bash
dotnet build src/SmoothDraw/SmoothDraw.csproj      # laptop
start src/SmoothDraw/bin/Debug/net8.0-windows/SmoothDraw.exe
```
A Debug copy takes over like the installed one (stops SmoothAnnotate; the installed SmoothDraw can't
start while it runs: one copy per session).

### On the home PC (E:\tools\dotnet)
⚠️ **A plain `dotnet restore` fails there** (`Unable to find fallback package folder 'C:\Program Files
(x86)\Microsoft Visual Studio\Shared\NuGetPackages'`, from a leftover machine-wide
`C:\Program Files (x86)\NuGet\Config\Microsoft.VisualStudio.FallbackLocation.config`).
`RestoreFallbackFolders=clear` does NOT help. Use the nuget.config OUTSIDE the repo,
**`E:\tools\nuget-clean.config`** (nuget.org only, `<fallbackPackageFolders><clear />`,
`globalPackagesFolder` = `E:\tools\nuget-packages`), as `restore --configfile`, then `build` /
`publish --no-restore`. Keep the CLI state on E: too: `DOTNET_CLI_HOME=E:\tools\dotnet-home`.
- **Release, one command** (~20 s; `publish.ps1` restores with that config itself):
  `$env:DOTNET_CLI_HOME='E:\tools\dotnet-home'; powershell -File deploy\publish.ps1 -Dotnet E:\tools\dotnet\dotnet.exe -NuGetConfig E:\tools\nuget-clean.config`
- **Debug:** `E:\tools\dotnet\dotnet.exe restore src\SmoothDraw\SmoothDraw.csproj --configfile E:\tools\nuget-clean.config`
  once, then `E:\tools\dotnet\dotnet.exe build src\SmoothDraw\SmoothDraw.csproj --no-restore`.

### ⚠️ From a Claude desktop session: the MSIX redirect
A program started from a Claude Code session in the Claude desktop app runs inside Claude's MSIX
package: files it CREATES under AppData land in `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\…`,
visible only inside the package (a stale copy then hides the real `%LOCALAPPDATA%\SmoothDraw`). So:
judge the installed app, read its real files through a one-off scheduled task (outside the package),
and delete any `LocalCache\Local\SmoothDraw` a Debug run left. Named pipes, processes, E:\ and the
Start menu are not redirected. Install on the laptop and write its settings the same way: through a
one-off scheduled task (smoothzoom CLAUDE.md → Install / update, "From a Claude desktop session").
⚠️ On battery, a task with default settings sits "Queued" and never starts: give it
`-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries`.

## Install / update (laptop + home PC)
Its own folder, logon task and Start-menu entry. The build is self-contained (no .NET needed on the
target). Both machines build and install their own copy in place. **Merging to master deploys
nothing**: there is no CI and no server; a machine gets a new version only when someone runs these
steps on it.

| Machine | Installed at |
|---|---|
| Laptop | `%LOCALAPPDATA%\Programs\SmoothDraw` |
| Home PC (where Omri records) | `E:\apps\SmoothDraw` |

1. **Build**, from the repo root: `powershell -File deploy\publish.ps1` (home PC: the one command in
   "On the home PC"). It writes `publish\SmoothDraw\` (gitignored): `SmoothDraw.exe` + `install.ps1`.
   The icon is `assets/smoothdraw.ico` from `deploy/make_icons.py` (Pillow, run once, committed;
   re-running gives the same bytes). The tray icon is read back from the exe.
2. **Install:** `& publish\SmoothDraw\install.ps1 -Target E:\apps\SmoothDraw` (home PC) or
   `-Target "$env:LOCALAPPDATA\Programs\SmoothDraw"` (laptop).
3. **Pushing a build to the home PC over SSH** (smoothzoom CLAUDE.md → Install / update, step 3, with
   `SmoothDraw` in the names): an upload folder of your own (`E:/apps/SmoothDraw-incoming-<unique>`,
   checked not to exist first); its name never in an inline SSH command as a variable (that once ran
   `Remove-Item -Recurse -Force E:\apps`); `-LiteralPath` deletes only; 8 MB chunks checked by SHA-256
   (a single large `scp` stopped at ~52 MB and still exited 0).

What `deploy\install.ps1` does (safe to re-run; that is how you update):
- Stops SmoothDraw **and SmoothAnnotate**, waits for them to exit, copies the new files (retrying:
  Windows can hold the exe's lock for a moment).
- Registers the logon task **"SmoothDraw"**, running `SmoothDraw.exe --autostart` in the logged-on
  desktop (that is why it also works over SSH, where a direct launch lands in invisible session 0).
  - The task counts as running as long as the app does: no time limit (`ExecutionTimeLimit 0`) and
    both battery flags.
  - **Priority 4 = normal.** Task Scheduler's default (7) starts the app at BelowNormal.
  - A task registered over SSH can't be re-registered from a plain desktop shell ("Access is
    denied"): the script keeps the existing task when it runs the same exe, warns, and goes on. If
    the app is found stopped after an install: `Start-ScheduledTask SmoothDraw`.
- Writes the **Start-menu** entry `Start Menu\Programs\SmoothDraw.lnk` (the exe with `--toggle`), for
  the taskbar or the pen's top button. English name: WScript.Shell reads Hebrew-named `.lnk` files as
  empty.
- Ends by printing `running: SmoothDraw (pid …)`. Then `debug.log` should say `Toolbar: hidden from
  screen capture`.

Gotchas after an install:
- **A NEW build can start late, once, which is NOT a block.** An unknown unsigned exe is held for a
  Defender cloud check (cloud-protection events 2010): it starts 20 s–2 min late and the install
  prints `NOT running yet`. No 3077 = wait and check again. During the hold the file reads "in use",
  so an install run right after another can fail its copy: re-run it.
- **Smart App Control:** OFF on both machines (the laptop since 2026-10-27; it cannot be turned back on
  without resetting Windows). If an install ever will not run, check for a block: CodeIntegrity event
  3077, "did not meet the Enterprise signing level requirements" (`Get-WinEvent -LogName
  'Microsoft-Windows-CodeIntegrity/Operational'`). Never try to get around SAC: the only ways are
  Omri turning it off or a real code-signing certificate.

