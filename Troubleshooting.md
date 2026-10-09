# Troubleshooting

Common issues and solutions for Markdown Editor for Humans.

---

## Installation Issues

### Extension Not Showing Up After Installation

**Problem:** Extension installed but not appearing in the editor.

**Solutions:**

1. **Reload VS Code window:**
   - Press `Ctrl+Shift+P` / `Cmd+Shift+P`
   - Type "Developer: Reload Window"
   - Press Enter

2. **Verify installation:**
   - Open Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`)
   - Search for "Markdown Editor for Humans"
   - Should show "Installed" status

3. **Reinstall if needed:**
   - Uninstall the extension
   - Reload VS Code
   - Reinstall from marketplace
   - Reload again

---

### Can't Find "Open with Markdown Editor for Humans" Option

**Problem:** Right-click menu doesn't show the option.

**Solutions:**

1. **Use Command Palette:**
   - Press `Ctrl+Shift+P` / `Cmd+Shift+P`
   - Type "Open with Markdown Editor for Humans"
   - Select the command

2. **Set as default editor:**
   - Right-click any `.md` file
   - Select "Open With..."
   - Choose "Markdown Editor for Humans"
   - Check "Configure default editor for '*.md'..."

3. **If still not working:**
   - Close all markdown files
   - Reload VS Code window
   - Try again

---

### Extension Conflicts

**Problem:** Other markdown extensions causing conflicts.

**Solution:**

**Disable conflicting extensions:**
1. Open Extensions panel
2. Find these extensions (if installed):
   - "Markdown Preview Enhanced"
   - "Markdown All in One"
   - Other markdown preview extensions
3. Click gear icon ⚙️ → "Disable"
4. Reload VS Code

**Note:** You can keep them installed but disabled for specific workspaces.

---

## Editing Issues

### Enter Key Behavior in Tables

**Problem:** Pressing Enter in table cells creates new paragraphs, breaking table formatting.

**Workaround:**

1. **Avoid pressing Enter in table cells:**
   - Use `Tab` to move to next cell
   - Use `Shift+Tab` to move to previous cell

2. **For line breaks within cells:**
   - Use `Shift+Enter` if supported
   - Or use source view to add `<br>` tags manually

3. **To fix broken tables:**
   - Toggle to source view (`</>` button)
   - Remove extra paragraph tags in cells
   - Keep cell content on single line
   - Toggle back to WYSIWYG

---

### Enter Key Before Images Not Working as Expected

**Problem:** Pressing Enter when cursor is positioned before an image (left highlight visible) creates paragraph after image instead of before.

**Workaround:**

1. **Use source view:**
   - Toggle to source view (`</>` button)
   - Manually add blank lines before image
   - Toggle back to WYSIWYG

2. **Alternative approach:**
   - Position cursor after the image
   - Press Enter to create new line
   - Move content as needed

**Status:** Under investigation for future fix.

---

### Theme Colors Not Matching

**Problem:** Editor colors don't match VS Code theme.

**Solutions:**

1. **Reload VS Code:**
   - Press `Ctrl+Shift+P` / `Cmd+Shift+P`
   - Type "Developer: Reload Window"
   - Press Enter

2. **Check theme settings:**
   - Verify VS Code theme is applied correctly
   - Change theme: `Ctrl+K Ctrl+T` / `Cmd+K Cmd+T`
   - Editor should update automatically

3. **If colors still wrong:**
   - Close the markdown file
   - Reload VS Code
   - Reopen the file

---

## Image Issues

### Drag-Drop Not Working in Cursor IDE

**Problem:** Dragging image files from workspace file explorer into editor doesn't work in Cursor IDE.

**Workaround:**

1. **Use image insert button:**
   - Click image button in toolbar
   - Browse and select image
   - Choose workspace folder
   - Image inserted

2. **Drag from external location:**
   - Drag from Finder/File Explorer (outside workspace)
   - May work better than workspace drag-drop

3. **Use source view:**
   - Toggle to source view
   - Manually add image markdown: `![Alt text](path/to/image.png)`

**Note:** This issue is specific to Cursor IDE. Drag-drop works correctly in VS Code and Windsurf.

---

### Images Not Showing in Editor

**Problem:** Images don't display, showing broken image icon.

**Solutions:**

1. **Check image path:**
   - Toggle to source view
   - Verify image path is correct
   - Use relative paths from document location

2. **Check image exists:**
   - Verify file exists at specified path
   - Check file name spelling (case-sensitive on some systems)

3. **Use workspace-relative paths:**
   - Store images in workspace folder
   - Use relative paths: `./images/photo.png`
   - Avoid absolute paths

4. **Supported formats:**
   - PNG, JPG, JPEG, GIF, SVG, WebP
   - If using uncommon format, convert to PNG/JPG

---

### Large Images Slow to Load

**Problem:** Very large images (>10MB) take time to process.

**Solution:**

1. **Use auto-resize:**
   - When prompted, choose suggested resolution
   - Reduces file size significantly
   - Maintains visual quality

2. **Pre-optimize images:**
   - Use external tool to compress images
   - Target: < 2MB file size
   - Target: < 2000px dimensions

3. **Consider image format:**
   - Use JPEG for photos (smaller file size)
   - Use PNG for screenshots/graphics
   - Use WebP for best compression (modern format)

---

## Export Issues

### PDF Export - Images Not Showing

**Problem:** Images don't appear in exported PDF.

**Solutions:**

1. **Use local image paths:**
   - Store images in workspace folder
   - Use relative paths from document
   - Avoid HTTP/HTTPS URLs

2. **Download remote images:**
   - If using remote images (http://...)
   - Download them locally first
   - Update markdown to use local paths
   - Then export

3. **Check image paths:**
   - Toggle to source view
   - Verify all image paths are correct
   - Use `./folder/image.png` format

---

### DOCX Export - Images Not Showing

**Problem:** Images don't appear in exported Word document.

**Solutions:**

1. **Same as PDF export:**
   - Use local image paths only
   - Download remote images
   - Avoid `vscode-webview://` URLs

2. **Verify in editor first:**
   - Ensure images show in WYSIWYG view
   - If images work in editor, they should export
   - If not, fix paths first

3. **Post-export fix:**
   - Open DOCX in Word
   - Manually insert missing images
   - Save document

---

### Mermaid Diagrams Not Exporting

**Problem:** Mermaid diagrams don't appear correctly in PDF/DOCX export.

**Workaround:**

1. **Verify diagram renders first:**
   - Check diagram displays in editor
   - Fix any syntax errors
   - Ensure diagram is valid

2. **Export as image alternative:**
   - Take screenshot of rendered diagram
   - Save as image file
   - Replace mermaid code with image reference
   - Then export

**Status:** Mermaid export is a known limitation. Improvements planned for future versions.

---

## Performance Issues

### Slow Editing with Large Documents

**Problem:** Editor becomes slow with documents over 10,000 lines.

**Solutions:**

1. **Split document:**
   - Break into multiple files
   - One file per major section
   - Link files together if needed

2. **Close other files:**
   - Close unnecessary tabs
   - Free up memory
   - Focus on current document

3. **Reduce extensions:**
   - Disable unused VS Code extensions
   - Especially other markdown extensions
   - Reload VS Code

4. **Restart VS Code:**
   - Close and reopen VS Code
   - Clears memory caches
   - Improves performance

---

### High Memory Usage

**Problem:** VS Code using too much memory.

**Solutions:**

1. **Close unused files:**
   - Close tabs you're not editing
   - Keep only current file open

2. **Optimize images:**
   - Use auto-resize for large images
   - Remove unused images from workspace

3. **Restart VS Code:**
   - File → Exit (or Quit)
   - Reopen VS Code
   - Memory usage resets

---

## Code Block Issues

### No Syntax Highlighting in Code Blocks

**Problem:** Code blocks show plain text without colors.

**Solution:**

1. **Specify language:**
   - Toggle to source view
   - Change ` ```` to ` ```javascript` (or your language)
   - Toggle back to WYSIWYG
   - Syntax highlighting appears

2. **Supported languages:**
   - JavaScript, TypeScript, Python, Java
   - C, C++, C#, Go, Rust
   - Ruby, PHP, HTML, CSS, Bash
   - And more!

3. **Language not supported:**
   - Use generic code formatting
   - Syntax highlighting may not be available
   - Code still displays in monospace font

---

### Can't See Code Block Language

**Problem:** No indication of which language a code block uses.

**Workaround:**

1. **Use source view:**
   - Toggle to source view (`</>` button)
   - Language shown in opening fence: ` ```javascript`
   - Edit language if needed
   - Toggle back to WYSIWYG

**Status:** Language indicator UI is planned for future versions.

---

## General Issues

### Extension Not Responding

**Problem:** Extension freezes or doesn't respond.

**Solutions:**

1. **Reload window:**
   - `Ctrl+Shift+P` / `Cmd+Shift+P`
   - "Developer: Reload Window"

2. **Check webview developer tools:**
   - `Ctrl+Shift+P` / `Cmd+Shift+P`
   - "Developer: Open Webview Developer Tools"
   - Check console for errors
   - Report errors on GitHub

3. **Restart VS Code:**
   - Close VS Code completely
   - Reopen and try again

---

### Changes Not Saving

**Problem:** Edits don't save to file.

**Solutions:**

1. **Check auto-save:**
   - File → Auto Save (enable if disabled)
   - Or manually save: `Ctrl+S` / `Cmd+S`

2. **Verify file isn't read-only:**
   - Check file permissions
   - Ensure file isn't locked by another program

3. **Check for save errors:**
   - Look for error messages in status bar
   - Check VS Code's Output panel

---

### Document Outline Not Updating

**Problem:** Sidebar outline doesn't show latest headings.

**Solutions:**

1. **Save the file:**
   - Press `Ctrl+S` / `Cmd+S`
   - Outline updates after save

2. **Reload editor:**
   - Close the markdown file
   - Reopen it
   - Outline rebuilds

3. **Check headings:**
   - Ensure using proper heading format (# H1, ## H2, etc.)
   - Verify headings are valid

---

## Getting More Help

### Before Reporting Issues

1. **Check this troubleshooting guide**
2. **Search existing issues:** [GitHub Issues](https://github.com/concretios/markdown-for-humans/issues)
3. **Check FAQ:** [FAQ Page](FAQ)
4. **Ask in discussions:** [GitHub Discussions](https://github.com/concretios/markdown-for-humans/discussions)

### Reporting Bugs

When reporting issues, please include:

1. **Screen recording** (highly recommended):
   - Use [Loom.com](https://www.loom.com) or similar
   - Show the bug happening
   - Makes reproduction much easier

2. **Steps to reproduce:**
   - What you did before the issue
   - What you expected to happen
   - What actually happened

3. **Environment:**
   - VS Code version (or IDE name/version)
   - Extension version
   - Operating system
   - File size (if relevant)

4. **Screenshots** (optional):
   - Error messages
   - Unexpected behavior
   - Supplements the video

**Report bugs:** [New Issue](https://github.com/concretios/markdown-for-humans/issues/new)

---

## Known Limitations

These are design limitations, not bugs:

### Large Document Performance
- Documents over 10,000 lines may be slower
- **Workaround:** Split into multiple files

### Image Processing
- Very large images (>10MB) take longer to process
- **Workaround:** Use auto-resize feature

### PDF/DOCX Export
- Remote images (HTTP URLs) may not embed
- **Workaround:** Download images locally first

---

**[← Back to Home](Home)** | **[User Guide →](User-Guide)** | **[FAQ →](FAQ)**
