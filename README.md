# Meta Dark

A true-black OLED dark color theme for Visual Studio Code featuring subtle layered charcoal surfaces, electric blue accents, and crisp, high-contrast syntax highlighting.

Created by **Yoon Sangjun**.

![Meta Dark — TypeScript & Integrated Terminal](images/preview-typescript.png)

## Highlights

- **True-black OLED canvas** (`#000000`) with minimal `#0d0d0d` and `#161616` surface separation
- **Electric blue focus & cursor accents** (`#0082fb`, `#0064e0`)
- **Semantic token highlighting** with bold keywords, italic comments, and distinct types, functions, properties, and literals
- **Clear diagnostic & Git colors** for quick scanning across the editor and explorer

## Screenshots

### Python & Search Panel
![Meta Dark — Python & Search Panel](images/preview-python.png)

### Split View — TSX & Theme JSON
![Meta Dark — Split View TSX & JSON](images/preview-split.png)

### Color Palette
![Meta Dark — Color Palette](images/palette.png)

## Color Overview

| Role | Color |
| --- | --- |
| Editor Background | `#000000` |
| Sidebar / Status Bar | `#0d0d0d` |
| Input / Hover Surface | `#161616` |
| Borders & Dividers | `#262626` |
| Selection | `#0064e0` |
| Cursor / Focus Accent | `#0082fb` |
| Foreground | `#ededed` |
| Comments (italic) | `#737373` |
| Keywords (bold) | `#7ab8ff` |
| Functions / Methods | `#5ed6ff` |
| Strings | `#8ce8b5` |
| Classes / Types | `#ffc466` |
| Numbers / Constants | `#ff9e8a` |
| Properties / Parameters | `#9ed0ff` |
| HTML / JSX Tags | `#7dd8a6` |
| Errors / Deleted | `#ff6b81` |
| Warnings / Modified | `#ffc466` |
| Added / Success | `#3ddc97` |

## Installation

### From VSIX (local install)

1. Download or package `meta-dark-theme-1.0.0.vsix`:
   ```bash
   npx @vscode/vsce package
   ```
2. Install via CLI:
   ```bash
   code --install-extension meta-dark-theme-1.0.0.vsix
   ```
3. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), run **Preferences: Color Theme**, and select **Meta Dark**.

### From VS Code Marketplace

Once published, search for **Meta Dark** in the Extensions view (`Cmd+Shift+X` / `Ctrl+Shift+X`).

## License

[MIT](LICENSE)
