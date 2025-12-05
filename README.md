# Invisible Switcher

A minimal KDE window switcher that displays nothing during Alt+Tab switching.

## Description

Invisible Switcher removes all visual distractions when switching windows. If you find the default window switcher overlay distracting and prefer to rely on your mental model of open windows, this switcher is for you.

## Features

- **Zero UI**: No dialogs, no icons, no thumbnails
- **Lightweight**: Minimal resource usage
- **Distraction-free**: Focus on your workflow without visual interruptions
- **Works with all KWin shortcuts**: Alt+Tab, Alt+Shift+Tab, and custom shortcuts

## Installation

### From KDE Store
1. Open System Settings
2. Go to Window Management → Task Switcher
3. Click "Get New Task Switchers..."
4. Search for "Invisible Switcher"
5. Click Install

### Manual Installation
```bash
# Copy to KWin tabbox directory
cp -r InvisibleSwitcher ~/.local/share/kwin/tabbox/

# Restart KWin to detect the new switcher
kwin_x11 --replace &  # For X11
# or
kwin_wayland --replace &  # For Wayland
```

## Usage

1. Open System Settings
2. Go to Window Management → Task Switcher
3. Select "Invisible Switcher" from the dropdown
4. Click Apply

Now when you press Alt+Tab, windows will switch without any visual overlay.

### Recommended Setting

**Important**: It's highly recommended to enable "Show selected window" in the Task Switcher settings. Without this option enabled, you'll have no visual indicator of which window is currently selected when switching. This setting highlights the selected window, providing essential feedback even without the switcher UI.

## License

GPL-2.0-or-later

## Author

Daniel Bachmann <daniel.bachmann@web-trek.de>
