# folder-jump-bar

A thin input bar that sits above any Explorer window and jumps to a directory as you type.

## What it does

- Fuzzy match against your pinned folders, `Enter` opens the top hit in a new Explorer window.
- Keeps a history of last 50 jumps, `↑` walks back through it.
- Pins live in `%APPDATA%\folder-jump\pins.txt`, one path per line.
- Global hotkey `Ctrl+Alt+J` summons the bar anywhere.

## Usage

1. Start `folder-jump.exe` once — it registers the hotkey and idles in the tray.
2. Press `Ctrl+Alt+J`, type `pro`, `Tab` to cycle the matches, `Enter` to open.
3. Edit `pins.txt` to add network shares or project roots.

## Notes

- x64, .NET 8 self-contained, ~1.4 MB.
- Works on Windows 10 21H2+; classic Explorer only, Files/Tabbed Explorer untested.
- No install, no registry writes outside HKCU.

## License

MIT
