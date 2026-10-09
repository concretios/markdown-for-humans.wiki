# Installation Guide

This guide covers installing Markdown Editor for Humans across different IDEs and platforms.

---

## Quick Installation

Choose your IDE below for installation instructions:

### VS Code

**Option 1: Via Marketplace (Recommended)**
1. Visit [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=concretio.markdown-for-humans)
2. Click "Install"

**Option 2: Within VS Code**
1. Open Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for "Markdown Editor for Humans" or use the extension ID: `concretio.markdown-for-humans`
3. Click Install

**Option 3: Command Line**
```bash
code --install-extension concretio.markdown-for-humans
```

---

### Cursor / Windsurf / VSCodium / Other Open VSX IDEs

**Via Open VSX Registry:**
1. Open Extensions panel
2. Search for "Markdown Editor for Humans" or use the extension ID: `concretio.markdown-for-humans`
3. Install (automatically pulls from [Open VSX Registry](https://open-vsx.org/extension/concretio/markdown-for-humans))

**Direct Link:** [Open VSX Registry](https://open-vsx.org/extension/concretio/markdown-for-humans)

**Supported IDEs:**
- [Cursor](https://cursor.sh/)
- [Windsurf](https://codeium.com/windsurf)
- [VSCodium](https://vscodium.com/)
- [Gitpod](https://www.gitpod.io/)
- [Eclipse Theia](https://theia-ide.org/)
- Other Open VSX-compatible IDEs

---

## After Installation

### First Time Setup

1. **Open a markdown file**: Open any `.md` file in your workspace
2. **Launch the editor**: Right-click the file → **"Open with Markdown Editor for Humans"**
3. **Start writing!** The WYSIWYG editor will open

### Setting as Default Editor

To always open `.md` files with Markdown Editor for Humans:

1. Right-click any `.md` file
2. Select **"Open With..."**
3. Choose **"Markdown Editor for Humans"**
4. Check **"Configure default editor for '*.md'..."**
5. Select **"Markdown Editor for Humans"** from the dropdown

Now all markdown files will open with WYSIWYG editing by default.

---

## Using the Extension

### Basic Usage

1. **WYSIWYG Mode** (default): See formatted output as you type
2. **Source Mode**: Click the `</>` Source button in the toolbar to view/edit raw markdown
3. **Toggle between modes**: Click `</>` button anytime to switch

### Toolbar Features

The persistent toolbar at the top provides quick access to:

- Text formatting (bold, italic, strikethrough)
- Headings (H1-H6)
- Lists (ordered, unordered, task lists)
- Code blocks and inline code
- Tables
- Images
- Links
- Mermaid diagrams
- Math/LaTeX
- Export (PDF, DOCX)

[Learn more in the User Guide →](User-Guide)

---

## System Requirements

### Minimum Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| **VS Code** | 1.85.0+ | Or compatible IDE |
| **Operating System** | Windows 10+, macOS 10.15+, Linux | |
| **Memory** | 2GB RAM | Recommended 4GB+ for large documents |

### Recommended Setup

- **VS Code**: Latest stable version
- **Memory**: 4GB+ RAM for optimal performance
- **Display**: 1920x1080 or higher resolution for best toolbar experience

---

## Troubleshooting Installation

### Extension Not Showing Up

**Problem**: Extension installed but not appearing in the editor

**Solution**:
1. Reload VS Code: Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on Mac) → "Developer: Reload Window"
2. Verify installation: Open Extensions panel → Search "Markdown Editor for Humans" → Should show "Installed"
3. If still not working, try uninstalling and reinstalling

### Can't Find "Open with Markdown Editor for Humans"

**Problem**: Right-click menu doesn't show the option

**Solution**:
1. Use Command Palette: `Ctrl+Shift+P` / `Cmd+Shift+P`
2. Type: "Open with Markdown Editor for Humans"
3. Select the command
4. If this works, restart VS Code to fix the right-click menu

### Extension Conflicts

**Problem**: Other markdown extensions causing conflicts

**Solution**:
1. Disable other markdown preview extensions temporarily
2. Common conflicts: "Markdown Preview Enhanced", "Markdown All in One"
3. You can keep them installed but disable for specific workspaces

---

## Updating the Extension

### Auto-Update (Default)

VS Code automatically updates extensions by default. When a new version is available:
- You'll see a notification
- Extension will update automatically
- Reload window when prompted

### Manual Update

1. Open Extensions panel
2. Search "Markdown Editor for Humans"
3. If update available, click "Update" button
4. Reload window when prompted

### Check Current Version

1. Open Extensions panel
2. Find "Markdown Editor for Humans"
3. Version number shown below the extension name

---

## Uninstalling

### Via VS Code UI

1. Open Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Find "Markdown Editor for Humans"
3. Click the gear icon ⚙️
4. Select "Uninstall"
5. Reload window when prompted

### Via Command Line

```bash
code --uninstall-extension concretio.markdown-for-humans
```

---

## Next Steps

- **[User Guide](User-Guide)** - Learn how to use all features
- **[Features](Features)** - See what Markdown Editor for Humans can do
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** - Speed up your workflow
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

---

## Getting Help

If you encounter installation issues:

1. Check **[Troubleshooting](Troubleshooting)** page
2. Search **[GitHub Issues](https://github.com/concretios/markdown-for-humans/issues)**
3. Ask in **[GitHub Discussions](https://github.com/concretios/markdown-for-humans/discussions)**
4. Report a bug: **[New Issue](https://github.com/concretios/markdown-for-humans/issues/new)**

---

**[← Back to Home](Home)** | **[User Guide →](User-Guide)**
