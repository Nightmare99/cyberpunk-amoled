# Cyberpunk AMOLED

A true **AMOLED black** VS Code theme with neon **cyberpunk** colors.

## Colors

| Role | Color |
|---|---|
| Background | `#000000` (pure black) |
| Keywords & Operators | `#ff69b4` (hotpink) |
| Types & Classes | `#00ffff` (cyan) |
| Functions | `#00ff00` (lime) |
| Strings | `#ffff66` (yellow) |
| Numbers & Booleans | `#da70d6` (orchid) |
| Parameters | `#ffaa00` (amber) |
| Constants | `#ff8c00` (dark orange) |
| Comments | `#444444` (dim gray) |
| Foreground | `#e0e0e0` (light gray) |

## Install

1. Copy this folder into your VS Code extensions directory:
   - **macOS/Linux:** `~/.vscode/extensions/cyberpunk-amoled-theme`
   - **Windows:** `%USERPROFILE%\.vscode\extensions\cyberpunk-amoled-theme`
2. Restart VS Code
3. Open **Command Palette** → `Preferences: Color Theme` → select **Cyberpunk AMOLED**

Or package it:

```bash
npm install -g @vscode/vsce
cd cyberpunk-amoled-theme
vsce package
code --install-extension cyberpunk-amoled-*.vsix
```
