# Features

Markdown Editor for Humans includes everything you need for a modern writing experience.

---

## Core Features

### 🎨 True WYSIWYG Editing

![WYSIWYG Editing](https://raw.githubusercontent.com/concretios/markdown-for-humans/main/marketplace-assets/screenshots/Hero%20Image.png)

**What it does:**
- See your formatted output as you type, in real-time
- No split-pane preview needed
- Focus on content, not syntax
- Powered by TipTap editor framework

**How to use:**
- Just start typing! The editor shows formatted output by default
- Toggle to source view anytime with the `</>` button

---

### 📊 Advanced Table Editing

![Table Editing](https://raw.githubusercontent.com/concretios/markdown-for-humans/main/marketplace-assets/screenshots/Rich%20Table%20Editing.png)

**What it does:**
- Visual table editing with drag-to-resize columns
- Right-click context menus for quick actions
- Toolbar controls for adding/removing rows and columns
- Cell merging and alignment
- Tab navigation between cells

**How to use:**
- Insert table via toolbar button
- Click and drag column borders to resize
- Right-click for context menu (insert/delete rows/columns)
- Use dropdown in toolbar for table operations
- Tab key to move between cells

**Features:**
- ✅ Drag column borders to resize
- ✅ Add/remove rows and columns
- ✅ Sort table by column
- ✅ Cell alignment (left, center, right)
- ✅ Tab key navigation
- ✅ Context menu actions

---

### 📈 Mermaid Diagrams

![Mermaid Diagrams](https://raw.githubusercontent.com/concretios/markdown-for-humans/main/marketplace-assets/screenshots/Mermaid%20Diagram%20Support.png)

**What it does:**
- Create flowcharts, sequence diagrams, Gantt charts, and more
- 15 built-in templates to get started quickly
- Double-click to edit diagram code
- Live preview as you type

**Supported diagram types:**
- Flowcharts
- Sequence diagrams
- Class diagrams
- State diagrams
- Entity relationship diagrams
- Gantt charts
- Pie charts
- Git graphs
- User journey diagrams
- C4 diagrams
- Mindmaps
- Timeline diagrams
- And more!

**How to use:**
1. Click Mermaid button in toolbar
2. Choose from 15 built-in templates
3. Double-click rendered diagram to edit code
4. See live preview as you type

---

### 🖼️ Drag & Drop Images

![Drag Drop Images](https://raw.githubusercontent.com/concretios/markdown-for-humans/main/marketplace-assets/screenshots/Drag%20Drop%20Image%20Insertions.png)

**What it does:**
- Drag images directly into your document
- Automatic workspace folder organization
- In-place resizing with handles
- View image metadata overlay
- Automatic image optimization for large files

**Features:**
- ✅ Drag & drop from file explorer or desktop
- ✅ Choose workspace folder to save images
- ✅ Resize images with visual handles
- ✅ View image dimensions and file size
- ✅ Auto-resize prompt for images > 2MB or 2000px
- ✅ Maintains aspect ratio

**How to use:**
1. Drag image file into editor
2. Choose folder in workspace to save image
3. Image inserted with automatic path
4. Click image to show resize handles
5. Drag handles to resize (maintains aspect ratio)
6. Hover for metadata overlay

---

### 💻 Code Blocks with Syntax Highlighting

**Supported languages (11+):**
- JavaScript / TypeScript
- Python
- Java
- C / C++ / C#
- Go
- Rust
- Ruby
- PHP
- HTML / CSS
- Shell / Bash
- And more!

**Features:**
- ✅ Syntax highlighting for 11+ languages
- ✅ Line numbers
- ✅ Insert via toolbar button
- ✅ Toggle between WYSIWYG and source for editing

**How to use:**
1. Click code block button in toolbar
2. Type or paste your code
3. Use source view to specify language: ` ```javascript`

---

### 🔢 Math Support (LaTeX / KaTeX)

**What it does:**
- Beautiful mathematical equation rendering
- Inline math: `$equation$`
- Block math: `$$equation$$`
- Powered by KaTeX for fast rendering

**Examples:**

**Inline math:** `$E = mc^2$` renders as: $E = mc^2$

**Block math:**
```
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

**How to use:**
- Inline: Surround equation with single `$` signs
- Block: Surround equation with double `$$` signs
- Use source view for easier LaTeX editing

---

### 📄 Export to PDF and DOCX

**What it does:**
- Export your markdown documents to PDF or Word format
- Preserve formatting, tables, and code blocks
- Share documents with non-markdown users

**Features:**
- ✅ PDF export with styling
- ✅ DOCX export (Microsoft Word format)
- ✅ Preserves formatting and structure
- ✅ Includes tables and code blocks
- ✅ Maintains headings and lists

**How to use:**
1. Click export button in toolbar
2. Choose "Export to PDF" or "Export to DOCX"
3. Select save location
4. File saved and ready to share

**Known limitations:**
- Remote images (HTTP/HTTPS) may not embed correctly
- Mermaid diagrams may require verification before export
- See [Troubleshooting](Troubleshooting) for workarounds

---

### 🗂️ Document Outline

**What it does:**
- Automatic outline generation from headings
- Sidebar navigation for quick jumping
- Hierarchical structure view
- One-click navigation to any heading

**Features:**
- ✅ Auto-generated from H1-H6 headings
- ✅ Hierarchical tree view
- ✅ Click to jump to section
- ✅ Updates in real-time as you type

**How to use:**
- Outline appears automatically in sidebar
- Click any heading to jump to that section
- Outline updates as you add/edit headings

---

### 🎨 Theme Support

**What it does:**
- Seamlessly integrates with VS Code themes
- Automatic theme detection
- Light, Dark, and System theme support

**Features:**
- ✅ Inherits VS Code theme colors
- ✅ Light mode support
- ✅ Dark mode support
- ✅ System theme detection
- ✅ Custom theme colors respected

**How to use:**
- Editor automatically matches your VS Code theme
- Change VS Code theme: `Ctrl+K Ctrl+T` / `Cmd+K Cmd+T`
- Editor colors update automatically

---

### 📝 Word Count and Reading Time

**What it does:**
- Track your writing progress
- Estimate reading time
- Character, word, and paragraph counts

**Features:**
- ✅ Live word count
- ✅ Character count
- ✅ Paragraph count
- ✅ Estimated reading time
- ✅ Updates in real-time

**How to use:**
- Stats appear in bottom toolbar
- Updates automatically as you type
- Click for detailed breakdown

---

## Text Formatting

### Basic Formatting

- **Bold** - Select text → Click Bold button or `Ctrl+B` / `Cmd+B`
- *Italic* - Select text → Click Italic button or `Ctrl+I` / `Cmd+I`
- ~~Strikethrough~~ - Select text → Click Strikethrough button
- `Inline code` - Select text → Click inline code button
- Headings (H1-H6) - Click heading dropdown → Select level

### Lists

- **Unordered lists** - Click bullet list button
- **Ordered lists** - Click numbered list button
- **Task lists** - Click checkbox list button
  - [x] Task complete
  - [ ] Task pending

### Links

- **Insert link** - Select text → Click link button → Enter URL
- **Open link** - `Ctrl`+click (Windows/Linux) or `Cmd`+click (macOS); a plain click only places the cursor
- **Auto-linking** - Paste URL and it becomes clickable

---

## Advanced Features

### Source View Toggle

**What it does:**
- Toggle between WYSIWYG and raw markdown
- Edit raw markdown when needed
- Useful for complex formatting or troubleshooting

**How to use:**
- Click `</>` Source button in toolbar
- Edit raw markdown directly
- Click `</>` again to return to WYSIWYG

---

### Keyboard Shortcuts

All standard markdown shortcuts work, plus:
- `Ctrl+B` / `Cmd+B` - Bold
- `Ctrl+I` / `Cmd+I` - Italic
- `Ctrl+K` then `Ctrl+L` / `Cmd+K` then `Cmd+L` - Insert link
- `Tab` - Indent list item / Move to next table cell
- `Shift+Tab` - Outdent list item / Move to previous table cell

[See full keyboard shortcuts →](Keyboard-Shortcuts)

---

## What's Different from Other Editors?

| Feature | Markdown Editor for Humans | Traditional Editors |
|---------|---------------------|---------------------|
| **Preview** | Built-in WYSIWYG | Split-pane preview |
| **Tables** | Visual drag-to-resize | Manual syntax editing |
| **Images** | Drag & drop with resize | Manual path entry |
| **Mermaid** | 15 templates, double-click edit | Manual code editing |
| **Toolbar** | Persistent, always visible | Hidden in command palette |
| **Workflow** | No context switching | Switch between edit/preview |

---

## Performance Notes

### Large Documents

- Documents under 5,000 lines: Optimal performance
- Documents 5,000-10,000 lines: Good performance
- Documents over 10,000 lines: May experience slower editing
- **Recommendation**: Split very large documents into multiple files

### Image Processing

- Images under 2MB: Instant insertion
- Images 2MB-10MB: Auto-resize prompt offered
- Images over 10MB: May take longer to process
- **Recommendation**: Use auto-resize feature for large images

---

## Coming Soon

Features planned for future releases:

- Code block language picker UI
- Enhanced table editing features
- Plugin system for custom extensions
- Collaborative editing
- Cloud synchronization

---

## Feature Requests

Have an idea for a new feature?

1. Check [existing feature requests](https://github.com/concretios/markdown-for-humans/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
2. Open a [GitHub Discussion](https://github.com/concretios/markdown-for-humans/discussions)
3. Describe the problem it solves
4. Provide examples or mockups

---

**[← Back to Home](Home)** | **[User Guide →](User-Guide)** | **[Installation →](Installation)**
