# Windows Ethernet Lag Switch (Python → exe)

## Goal
A lightweight Windows GUI app that acts as a "lag switch" on a single **ethernet** (non-Wi-Fi) adapter.
Pressing a user-chosen hotkey performs `ipconfig /release` (drops IP = lag) and pressing again (toggle mode)
or releasing the key (hold mode) performs `ipconfig /renew` (restores IP). A Windows toast fires on every
enable/disable. Choices persist in plain text files and are re-promoted if deleted.

## Confirmed decisions
- **Adapter targeting:** auto-detect the active, non-Wi-Fi, non-virtual ethernet adapter via `ipconfig /all`
  parsing (or WMI `Win32_NetworkAdapter where NetConnectionID` + `NetAdapter` media type). Release/renew only
  that adapter: `ipconfig /release "<name>"` and `ipconfig /renew "<name>"`.
- **Toasts:** `win11toast` (`from win11toast import toast`) — pure WinRT, Win 10/11.
- **Packaging:** PyInstaller one-file build **with an app manifest that requests admin elevation**
  (release/renew require administrator). `python -m PyInstaller -F --uac-admin lag_switch.py`.

## Dependencies
- `keyboard` — global low-level keyboard hook (press + release events; needed for both modes), pure Python.
- `win11toast` — toast notifications.
- `tkinter` — built-in GUI (no extra deps), used for first-launch setup + status window.
- `pyinstaller` — build only.
- Standard lib: `subprocess`, `ctypes` (admin check), `os`, `re`, `threading`, `json`/`configparser`-free
  (we use simple text files per the request).

## Files
- `lag_switch.py` — entire app (single file, easy to build).
- `build.bat` (optional) — `pyinstaller -F --uac-admin lag_switch.py`.
- Config files written next to the exe (use `sys.executable` dir or `%APPDATA%`):
  - `lagswitch_hotkey.txt` — single line, e.g. `f9`.
  - `lagswitch_mode.txt` — single line, `toggle` or `hold`.

## Behavior detail

### Startup / config
1. Determine config dir = `os.path.dirname(sys.executable)` if frozen else script dir.
2. If either text file is missing → run **first-launch setup GUI**:
   - Prompt "Press a single key to use as hotkey" → capture next keydown via `keyboard.read_event()`,
     store lowercased key name (single key only; reject combos/modifiers).
   - Prompt mode choice: **Toggle** (press once on, press again off) vs **Hold** (active only while held).
   - Write both files.
3. If files exist → load hotkey + mode silently.

### Ethernet detection
- On enable/startup, enumerate adapters. Prefer WMI:
  `wmic nic where "NetEnabled=true and NetConnectionID is not null" get ...` or `Win32_NetworkAdapter`.
  Select adapter whose `NetConnectionID` exists, `MediaType`/`PhysicalAdapter=True`, and whose description
  does NOT contain "Wi-Fi"/"Wireless"/"WLAN" and is not a virtual/miniport (exclude "Microsoft", "Virtual",
  "Tunnel", "Pseudo"). Pick the first wired one. Fallback parser of `ipconfig /all` if WMI unavailable.
- Cache the chosen connection name. If none found → toast error + GUI message, do not crash.

### Lag on / off
- `enable()`: `subprocess.run(["ipconfig", "/release", conn_name], shell=False, check=False,
  capture_output=True, creationflags=CREATE_NO_WINDOW)`. Then toast "Lag switch ENABLED".
- `disable()`: `ipconfig /renew conn_name`. Then toast "Lag switch DISABLED".
- Run in a worker thread so the GUI/hook stays responsive. Guard against re-entrancy
  (track `active` state; ignore enable if already active, disable if not).
- For **hold mode**: on hotkey press → enable(); on hotkey release → disable().
  For **toggle mode**: on hotkey press → toggle state (enable/disable) + toast accordingly.

### Keyboard hook
- `keyboard.add_hotkey(hotkey, on_press)` for toggle, plus `keyboard.on_release_key(hotkey, on_release)`
  for hold. Or use a single `keyboard.hook` callback distinguishing press/release and matching the key name.
  Recommended: `keyboard.hook` with a callback checking `event.name == cfg.hotkey` and `event.event_type`.
- Suppress the hotkey (`suppress=True`) optionally so it doesn't reach games; keep an Escape-to-exit path.

### GUI (tkinter)
- Small always-on-top window showing: current hotkey, mode, adapter name, and live ON/OFF status.
- Buttons: "Re-detect adapter", "Change settings" (re-run setup + delete files), "Exit".
- Status label updates on enable/disable. Keep minimal.

### Admin handling
- At startup, check `ctypes.windll.shell32.IsUserAnAdmin()`. If not admin and frozen exe → relaunch with
  `runas` via `ShellExecuteW`. (Manifest `--uac-admin` also triggers prompt; this is a friendly in-app check.)

## Edge cases / risks
- **No ethernet adapter** → toast + GUI error, disable functionality gracefully.
- **Renew after release can take a few seconds** → show "restoring…" then "restored".
- **Hotkey conflicts with game input** → suppress is optional; default off to avoid stealing keys unexpectedly.
- **Files deleted mid-run** → app only reads at startup; changing settings requires restart (GUI "Change
  settings" deletes files and restarts).
- **DHCP not enabled** → /release may warn; still attempt; toast result.
- **PyInstaller one-file + keyboard/win11toast** → both are pure Python (win11toast pulls winrt-* wheels);
  one-file bundle works. Test the exe on a real Windows box.

## Build / run steps
1. `pip install keyboard win11toast pyinstaller`
2. `python lag_switch.py` (dev; must be Run as Administrator).
3. First launch → pick hotkey + mode.
4. `pyinstaller -F --uac-admin lag_switch.py` → `dist/lag_switch.exe`.

## Validation
- Run as admin; confirm first-launch prompts appear and files are written.
- Toggle mode: press hotkey → ethernet IP drops (verify in `ipconfig`), toast shows ENABLED; press again →
  IP renews, toast DISABLED.
- Hold mode: hold hotkey → released IP; release → renewed IP.
- Delete the two txt files → restart → setup prompts reappear.
- Build exe, run as admin, repeat the above end-to-end.
