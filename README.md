# monitor-input-toggle
Lightweight Windows DDC/CI system-tray utility and standalone installer to toggle external monitor input sources through DDC/CI (VCP 0x60) using a customizable global keyboard shortcut.

# Monitor Input Toggle

A lightweight Windows system-tray app and single-file installer (`MonitorInputToggleSetup.exe`) that detects your DDC/CI-capable monitor and lets you toggle its input source (`VCP 0x60`) using a customizable global keyboard shortcut.

## Features

- **Zero external dependencies:** Built with C# / WinForms targeting .NET Framework 4.x (preinstalled on Windows 10/11).
- **Automatic DDC/CI detection:** Uses `dxva2.dll` to read monitor model, MCCS version, current input source, and supported `VCP 0x60` input codes from the monitor's capabilities string.
- **Customizable global hotkey:** Interactive shortcut capture during setup (defaults to `Ctrl+Alt+M`) and changeable anytime via the tray menu (**Settings / Change Shortcut...**).
- **Single-file installer:** `MonitorInputToggleSetup.exe` embeds the tray app and custom icon (`app.ico`), installs to `%LOCALAPPDATA%\MonitorInputToggle` without requiring administrator privileges, creates optional Startup/Desktop/Start Menu shortcuts, and registers an uninstaller in Windows **Add or Remove Programs**.
- **CLI support:** Supports `--toggle`, `--set=0x01`, `--setup`, `--check`, `--modifiers=ctrl+alt`, and `--key=M`.

## Installation (End Users)

1. Download **`MonitorInputToggleSetup.exe`** from the [Releases](../../releases) page.
2. Run `MonitorInputToggleSetup.exe`.
3. Verify the auto-detected monitor and supported `VCP 0x60` inputs (click **Re-scan** if needed).
4. Click the shortcut box to set your preferred hotkey, choose **Input A** and **Input B**, and click **Install**.

> **Note:** DDC/CI must be enabled in your monitor's OSD menu. Some monitors stop responding to DDC/CI from a PC after switching away to another input, depending on the monitor firmware and cable connection.

## Usage

- Press your configured shortcut (default **`Ctrl+Alt+M`**) to toggle between **Input A** and **Input B**.
- Right-click the **Monitor Input Toggle** icon in the system tray to:
  - Toggle input source manually
  - Switch directly to Input A or Input B
  - Open **Settings / Change Shortcut...**
  - Open the log (`%LOCALAPPDATA%\MonitorInputToggle\monitor-input-toggle.log`)
  - Exit

Settings are saved to `%LOCALAPPDATA%\MonitorInputToggle\settings.ini`.

## Building from Source

No Visual Studio or SDK installation is required—Windows includes the C# compiler (`csc.exe`) with .NET Framework 4.x:

```powershell
$csc = "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe"

# 1. Generate app.ico
& $csc /nologo /out:MakeIcon.exe /reference:System.Drawing.dll MakeIcon.cs
.\MakeIcon.exe app.ico

# 2. Build the tray application
& $csc /nologo /target:winexe /win32icon:app.ico /out:MonitorInputToggle.exe /reference:System.Drawing.dll /reference:System.Windows.Forms.dll MonitorInputToggle.cs

# 3. Build the standalone single-EXE installer
& $csc /nologo /target:winexe /win32icon:app.ico /resource:MonitorInputToggle.exe,MonitorInputToggle.exe /out:MonitorInputToggleSetup.exe /reference:System.Drawing.dll /reference:System.Windows.Forms.dll MonitorInputToggleSetup.cs
```

## Project Files

- `MonitorInputToggle.cs` — System-tray hotkey listener, DDC/CI controller (`dxva2.dll`), and settings dialog
- `MonitorInputToggleSetup.cs` — Standalone GUI installer & uninstaller (`--uninstall`)
- `MakeIcon.cs` — Generates the multi-size `app.ico` application icon

## Uninstall

Uninstall anytime from Windows **Settings → Apps → Installed apps → Monitor Input Toggle**, or run:

```powershell
"$env:LOCALAPPDATA\MonitorInputToggle\Uninstall.exe" --uninstall
```
