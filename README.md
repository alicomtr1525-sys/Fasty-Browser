<img width="1024" height="1024" alt="fasty-icon" src="https://github.com/user-attachments/assets/c742bb80-71a1-43cd-9ecf-a37a5ba04a14" />![Uploading fasty-icon.svg…]()


# Fasty

A minimal DuckDuckGo-based browser for Windows, built on Electron with a Windows 11 style interface.

## Features

- First-run setup: light, dark or automatic theme, tabs on or off, language
- Simple tab bar and address bar, one renderer process per tab
- Search suggestions on the start page
- Optional experimental memory saving, including sleeping idle tabs
- Custom start page with your own background image
- Hides promotions and AI prompts on search result pages
- English and Turkish

## Shortcuts

Ctrl+T, Ctrl+W, Ctrl+Tab, Ctrl+L, Ctrl+R / F5, Alt+Left / Right, Ctrl +/-/0

## Requirements

64-bit Windows 10 or 11.

## Building (Linux)

1. Download `electron-v45.8.2-win32-x64.zip` from the Electron releases and extract it to `win/`.
2. Rename `win/electron.exe` to `Fasty.exe` and delete `win/resources/default_app.asar`.
3. Run `makensis fasty.nsi`.

## Known limitations

- No automatic updates.
- No history, bookmarks or extension support.
- The installer is unsigned, so SmartScreen may warn you.
