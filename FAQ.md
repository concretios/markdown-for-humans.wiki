# Frequently Asked Questions (FAQ)

Common questions about Markdown Editor for Humans.

---

## General Questions

### What is Markdown Editor for Humans?

Markdown Editor for Humans is a VS Code extension that provides true WYSIWYG (What You See Is What You Get) editing for markdown files. Unlike traditional markdown editors that show you raw syntax or split-pane previews, Markdown Editor for Humans lets you see your formatted output as you type, just like a word processor.

---

### Is it really free?

**Yes, 100% free.** No trials, no limits, no paywalls, ever.

We believe the best tools should be accessible to everyone. The extension is open-source under the MIT license.

---

### Which IDEs are supported?

**Fully supported:**
- VS Code (1.85.0+)
- Cursor
- Windsurf
- VSCodium
- Gitpod
- Eclipse Theia
- Other Open VSX-compatible IDEs

**Installation:** See [Installation Guide](Installation)

---

### Do I need to uninstall other markdown extensions?

**No, but you may want to disable them.**

Markdown Editor for Humans can coexist with other extensions, but some may conflict:
- "Markdown Preview Enhanced"
- "Markdown All in One"

**Recommendation:** Disable conflicting extensions when using Markdown Editor for Humans.

---

### Can I still edit the raw markdown?

**Yes!** Click the `</>` Source button in the toolbar to toggle between:
- **WYSIWYG mode** - See formatted output
- **Source mode** - Edit raw markdown syntax

You can switch anytime without losing changes.

---

## Features

### Does it support tables?

**Yes!** Markdown Editor for Humans has advanced table editing:
- ✅ Drag column borders to resize
- ✅ Right-click context menu for row/column operations
- ✅ Toolbar controls for adding/removing rows and columns
- ✅ Cell alignment (left, center, right)
- ✅ Tab key navigation between cells

[Learn more about tables →](User-Guide#working-with-tables)

---

### Can I use Mermaid diagrams?

**Yes!** Mermaid diagrams are fully supported:
- ✅ 15 built-in templates
- ✅ Double-click to edit
- ✅ Live preview as you type
- ✅ Supports flowcharts, sequence diagrams, Gantt charts, and more

[Learn more about Mermaid →](User-Guide#mermaid-diagrams)

---

### Does it support math equations (LaTeX)?

**Yes!** Math support via KaTeX:
- ✅ Inline math: `$equation$`
- ✅ Block math: `$$equation$$`
- ✅ Fast rendering
- ✅ Wide range of LaTeX symbols supported

[Learn more about math →](User-Guide#math-equations)

---

### Can I export to PDF or Word?

**Yes!** Export features included:
- ✅ Export to PDF
- ✅ Export to DOCX (Microsoft Word)
- ✅ Preserves formatting, tables, and code blocks

**Note:** Remote images (HTTP URLs) may not embed correctly. Use local images for best results.

[Learn more about exporting →](User-Guide#exporting-documents)

---

### Does it support code blocks with syntax highlighting?

**Yes!** Syntax highlighting for 11+ languages:
- JavaScript / TypeScript
- Python, Java, C/C++/C#
- Go, Rust, Ruby, PHP
- HTML, CSS, Bash
- And more!

[Learn more about code blocks →](User-Guide#code-blocks)

---

### Can I drag and drop images?

**Yes!** Advanced image support:
- ✅ Drag & drop from file explorer or desktop
- ✅ Choose workspace folder for organized storage
- ✅ Visual resizing with handles
- ✅ Automatic optimization for large images
- ✅ Metadata overlay (dimensions, file size)

[Learn more about images →](User-Guide#images-and-media)

---

## Usage Questions

### How do I open a file with Markdown Editor for Humans?

**Three methods:**

1. **Right-click menu (easiest):**
   - Right-click `.md` file
   - Select "Open with Markdown Editor for Humans"

2. **Command Palette:**
   - Press `Ctrl+Shift+P` / `Cmd+Shift+P`
   - Type "Open with Markdown Editor for Humans"

3. **Set as default:**
   - Right-click `.md` file → "Open With..."
   - Choose "Markdown Editor for Humans"
   - Check "Configure default editor for '*.md'..."

[Detailed instructions →](Installation#after-installation)

---

### How do I switch between WYSIWYG and source view?

Click the **`</>` Source** button in the toolbar.

You can switch anytime and your changes are preserved in both views.

---

### How do I insert a table?

1. Click the **table button** (grid icon) in toolbar
2. A 3x3 table is inserted
3. Click cells to edit content
4. Use `Tab` to move between cells
5. Right-click for more options (add/remove rows/columns)

[Full table guide →](User-Guide#working-with-tables)

---

### How do I resize images?

1. Click the image to select it
2. Resize handles appear on corners
3. Drag any handle to resize
4. Aspect ratio maintained automatically

[Full image guide →](User-Guide#images-and-media)

---

### How do I create a Mermaid diagram?

1. Click the **Mermaid button** (flowchart icon) in toolbar
2. Choose from 15 templates
3. Template inserted with example code
4. Double-click to edit

[Full Mermaid guide →](User-Guide#mermaid-diagrams)

---

### Why isn't my code block syntax highlighted?

You need to **specify the language** in source view:

1. Toggle to source view (`</>` button)
2. Change ` ```` to ` ```javascript` (or your language)
3. Toggle back to WYSIWYG
4. Syntax highlighting appears

[Supported languages →](Features#code-blocks-with-syntax-highlighting)

---

### How do I use the document outline?

The **outline appears automatically** in the sidebar:
- Auto-generated from headings (H1-H6)
- Click any heading to jump to that section
- Updates in real-time as you edit

**Tip:** Use proper heading hierarchy (H1 → H2 → H3) for best results.

---

## Performance Questions

### What size documents can it handle?

**Performance guide:**
- **< 5,000 lines:** Optimal performance
- **5,000-10,000 lines:** Good performance
- **> 10,000 lines:** May experience slower editing

**Recommendation:** Split very large documents into multiple files.

---

### Why is the editor slow with my large document?

**Solutions:**

1. **Split document:** Break into smaller files (< 5,000 lines each)
2. **Close other files:** Keep only current file open
3. **Restart VS Code:** Clears memory caches
4. **Optimize images:** Use auto-resize for large images

[More performance tips →](Troubleshooting#performance-issues)

---

### Why do large images take time to load?

Images over 10MB take longer to process.

**Solutions:**
1. Use the **auto-resize feature** when prompted
2. Pre-optimize images (target: < 2MB)
3. Use JPEG for photos, PNG for graphics

[Image optimization guide →](User-Guide#image-optimization)

---

## Troubleshooting

### The extension isn't showing up after installation. What do I do?

1. **Reload VS Code:**
   - `Ctrl+Shift+P` / `Cmd+Shift+P`
   - "Developer: Reload Window"

2. **Verify installation:**
   - Extensions panel → Search "Markdown Editor for Humans"
   - Should show "Installed"

3. **Reinstall if needed**

[Full troubleshooting →](Troubleshooting#installation-issues)

---

### Images aren't showing in my document. Why?

**Common causes:**

1. **Wrong path:** Use relative paths from document location
2. **File doesn't exist:** Check file exists at specified path
3. **Unsupported format:** Use PNG, JPG, GIF, SVG, WebP

**Solution:** Toggle to source view and verify image path is correct.

[Image troubleshooting →](Troubleshooting#image-issues)

---

### My table formatting broke. How do I fix it?

**Likely cause:** Pressed Enter inside a table cell (creates paragraphs).

**Solution:**
1. Toggle to source view (`</>` button)
2. Remove extra paragraph tags in cells
3. Keep cell content on single line
4. Toggle back to WYSIWYG

**Prevention:** Use `Tab` to move between cells, not `Enter`.

[Table troubleshooting →](Troubleshooting#enter-key-behavior-in-tables)

---

### Export to PDF/Word isn't including my images. Why?

**Common causes:**

1. **Remote images (HTTP URLs):** Don't embed in exports
2. **Wrong image paths:** Use relative paths
3. **Images outside workspace:** Store images in workspace folder

**Solution:**
- Download remote images locally
- Use relative paths: `./images/photo.png`
- Store images in workspace

[Export troubleshooting →](Troubleshooting#export-issues)

---

### Drag and drop images doesn't work in Cursor IDE. Why?

This is a **known issue specific to Cursor IDE**. Drag-drop works in VS Code and Windsurf.

**Workaround:**
1. Use the **image insert button** in toolbar
2. Or drag from external location (Finder/desktop)
3. Or use source view to add image manually

[More details →](Troubleshooting#drag-drop-not-working-in-cursor-ide)

---

## Advanced Questions

### Can I customize keyboard shortcuts?

**Yes!** Use VS Code's keyboard shortcut settings:

1. File → Preferences → Keyboard Shortcuts
2. Search for "Markdown Editor for Humans"
3. Click pencil icon to customize
4. Enter your preferred shortcut

[Default shortcuts →](Keyboard-Shortcuts)

---

### Can I use this for documentation?

**Absolutely!** Markdown Editor for Humans is perfect for:
- Project documentation
- README files
- Technical writing
- Knowledge bases
- Blog posts (markdown-based)
- Personal notes

**Tip:** Use the document outline for easy navigation of long docs.

---

### Does it work with Git version control?

**Yes!** Markdown files work great with Git:
- Changes show clearly in diffs
- Easy to review in source view
- Commit image folders to keep everything together
- Collaborate with team members

**Recommendation:** Use meaningful commit messages and review changes in source view before committing.

---

### Can I collaborate with others?

**Yes!** Standard markdown collaboration works:
- Share files via Git
- Multiple people can edit (standard Git workflow)
- Export to PDF/DOCX for non-technical reviewers
- Use source view for merge conflict resolution

**Note:** Real-time collaborative editing is planned for future versions.

---

### Is there a mobile app?

**No.** Markdown Editor for Humans is a VS Code extension and requires VS Code or a compatible IDE.

**Alternatives for mobile:**
- Edit files in standard markdown editors on mobile
- Changes sync via Git/cloud storage
- Open in Markdown Editor for Humans on desktop for WYSIWYG editing

---

### How do I contribute or report bugs?

**We welcome contributions!**

- **Report bugs:** [GitHub Issues](https://github.com/concretios/markdown-for-humans/issues)
- **Ask questions:** [GitHub Discussions](https://github.com/concretios/markdown-for-humans/discussions)
- **Contribute code:** See [CONTRIBUTING.md](https://github.com/concretios/markdown-for-humans/blob/main/CONTRIBUTING.md)
- **Request features:** Open a discussion or issue

**Tip:** Include screen recordings when reporting bugs (makes reproduction much easier).

---

### What's the difference between this and other markdown editors?

| Feature | Markdown Editor for Humans | Traditional Editors |
|---------|---------------------|---------------------|
| **Preview** | Built-in WYSIWYG | Split-pane preview |
| **Tables** | Visual drag-to-resize | Manual syntax editing |
| **Images** | Drag & drop with resize handles | Manual path entry |
| **Mermaid** | 15 templates, double-click edit | Manual code editing |
| **Toolbar** | Persistent, always visible | Hidden in command palette |
| **Workflow** | No context switching | Switch between edit/preview |
| **Learning curve** | Immediate, intuitive | Need to learn markdown syntax |

**Philosophy:** We believe writing should feel natural, not technical.

---

### What technology powers this extension?

**Built with:**
- [TipTap](https://tiptap.dev/) - Headless editor framework
- [KaTeX](https://katex.org/) - Fast math rendering
- [Mermaid](https://mermaid.js.org/) - Diagram generation
- [VS Code Extension API](https://code.visualstudio.com/api)

**Open source:** [GitHub Repository](https://github.com/concretios/markdown-for-humans)

---

## Still Have Questions?

- **[User Guide](User-Guide)** - Complete feature walkthrough
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[GitHub Discussions](https://github.com/concretios/markdown-for-humans/discussions)** - Ask the community
- **[GitHub Issues](https://github.com/concretios/markdown-for-humans/issues)** - Report bugs or request features

---

**[← Back to Home](Home)** | **[User Guide →](User-Guide)** | **[Troubleshooting →](Troubleshooting)**
