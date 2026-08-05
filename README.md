# KeyGuard

**KeyGuard** is a lightweight Windows keyboard utility.

**Stop accidental activation of `Caps Lock`, `Num Lock`, `F1`, `F12` and other disruptive keys while maintaining access to them.**

## Screenshot

![KeyGuard Tooltip](screenshots/tooltip.png)

## Features

- Prevents accidental activation of disruptive keys
- Preserves standard Windows editing shortcuts
- Runs quietly in the Windows notification area (system tray)
- Portable standalone executable (no installation required)
- Optional AutoHotkey source included

## Guarded Keys

Hold **`Ctrl` + `Shift`** to use:

- **`Caps Lock`**
- **`Num Lock`**
- **`Scroll Lock`**
- **`Insert`**
- **`F1`**  (Help)
- **`F12`** (Browser > Dev Tools, Full Screen, etc.)

## Behavior

| Key | Normal Press | `Ctrl` + `Shift` + Key |
|------|--------------|--------------------|
| `Caps Lock` | Ignored | Toggle `Caps Lock` |
| `Num Lock` | Ignored | Toggle `Num Lock` |
| `Scroll Lock` | Ignored| Toggle `Scroll Lock` |
| `Insert` |Ignored | Toggle `Insert/Overtype` mode |
| `F1` | Ignored | Normal `F1` |
| `F12` | Ignored | Normal `F12` |

## Windows Shortcuts Preserved

KeyGuard preserves common Windows editing shortcuts.
- `Ctrl + Insert`  → Copy
- `Shift + Insert` → Paste
  
## Requirements

### Exwcutable
- Windows 10/11
-
### Script
- Windows 10/11
- AutoHotkey v2.x

## Installation

### Executable

1. Download the latest **KeyGuard.exe** from the project's **Releases** page.
2. Run **KeyGuard.exe**.
3. Add a shortcut to your Startup folder (Optional).

### AutoHotkey Script

1. Install AutoHotkey v2.x.
2. Download the latest **KeyGuard.ahk** from the project's **Releases** page.
3. Run **KeyGuard.ahk**.
4. Add a shortcut to your Startup folder (Optional).
   
## System Tray

KeyGuard runs in the Windows notification area (system tray). 
Hover over the tray icon to view the guarded keys.
Right-click the icon to pause or exit.

## License

MIT

---

Suggestions, bug reports, and improvements are welcome.
