# User Guide

Complete walkthrough of Markdown Editor for Humans features and workflows.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [The Interface](#the-interface)
3. [Basic Editing](#basic-editing)
4. [Working with Tables](#working-with-tables)
5. [Images and Media](#images-and-media)
6. [Code Blocks](#code-blocks)
7. [Mermaid Diagrams](#mermaid-diagrams)
8. [Math Equations](#math-equations)
9. [Exporting Documents](#exporting-documents)
10. [Tips and Tricks](#tips-and-tricks)

---

## Getting Started

### Opening a Markdown File

There are three ways to open a markdown file with Markdown Editor for Humans:

**Method 1: Right-click menu (Recommended)**
1. Right-click any `.md` file in the file explorer
2. Select **"Open with Markdown Editor for Humans"**

**Method 2: Command Palette**
1. Open a `.md` file
2. Press `Ctrl+Shift+P` / `Cmd+Shift+P`
3. Type "Open with Markdown Editor for Humans"
4. Select the command

**Method 3: Set as default editor**
1. Right-click any `.md` file
2. Select **"Open With..."**
3. Choose **"Markdown Editor for Humans"**
4. Check **"Configure default editor for '*.md'..."**
5. Now all `.md` files open with WYSIWYG by default

---

## The Interface

### Toolbar Overview

The persistent toolbar at the top provides quick access to all formatting options:

**Text Formatting:**
- Bold (`B` button)
- Italic (`I` button)
- Strikethrough (`S` button)
- Inline code (`` ` `` button)

**Structure:**
- Headings dropdown (H1-H6)
- Unordered list (bullet icon)
- Ordered list (numbered icon)
- Task list (checkbox icon)

**Content:**
- Link (chain icon)
- Image (picture icon)
- Table (grid icon)
- Code block (`<>` icon)
- Mermaid diagram (flowchart icon)
- Math equation (Σ icon)

**Actions:**
- Source view toggle (`</>` button)
- Export (download icon)
- Document outline (sidebar)

### Bottom Status Bar

Shows real-time writing statistics:
- Word count
- Character count
- Paragraph count
- Estimated reading time

### Sidebar Navigation

- Document outline (auto-generated from headings)
- Click any heading to jump to that section
- Hierarchical tree view

---

## Basic Editing

### Text Formatting

**Bold text:**
1. Select text you want to make bold
2. Click the `B` button in toolbar (or press `Ctrl+B` / `Cmd+B`)
3. Text appears bold immediately

**Italic text:**
1. Select text you want to italicize
2. Click the `I` button in toolbar (or press `Ctrl+I` / `Cmd+I`)
3. Text appears italic immediately

**Strikethrough:**
1. Select text you want to strike through
2. Click the `S` button in toolbar
3. Text appears with strikethrough

**Inline code:**
1. Select text you want as code
2. Click the `` ` `` button in toolbar
3. Text appears in monospace font with background

### Headings

**Creating headings:**
1. Place cursor on the line you want to make a heading
2. Click the headings dropdown in toolbar
3. Select heading level (H1-H6)
4. Line becomes a heading

**Heading hierarchy:**
- **H1** - Main document title (use once per document)
- **H2** - Major sections
- **H3** - Subsections
- **H4-H6** - Nested subsections

**Best practices:**
- Use H1 for document title
- Don't skip heading levels (H1 → H2 → H3, not H1 → H3)
- Headings auto-populate the document outline

### Lists

**Unordered (bullet) list:**
1. Click the bullet list button in toolbar
2. Type your first item
3. Press `Enter` to create next item
4. Press `Tab` to indent (create sub-item)
5. Press `Shift+Tab` to outdent
6. Press `Enter` twice to exit list

**Ordered (numbered) list:**
1. Click the numbered list button in toolbar
2. Type your first item
3. Press `Enter` to create next item (auto-increments number)
4. Press `Tab` to indent (creates sub-numbering)
5. Press `Shift+Tab` to outdent

**Task list:**
1. Click the task list button in toolbar
2. Type your task
3. Click checkbox to mark complete/incomplete
4. Press `Enter` to create next task

### Links

**Creating a link:**
1. Select the text you want to link
2. Click the link button (chain icon) in toolbar
3. Enter the URL in the dialog
4. Click OK
5. Text becomes a clickable link

**Editing a link:**
1. Click the linked text
2. Click the link button again
3. Modify the URL
4. Click OK

**Opening a link:**
- `Ctrl`+click (Windows/Linux) or `Cmd`+click (macOS) the linked text
- A plain click only places the cursor, so you can edit the link text

**Removing a link:**
1. Click the linked text
2. Click the link button
3. Clear the URL field
4. Click OK

---

## Working with Tables

### Creating a Table

1. Click the table button (grid icon) in toolbar
2. Default 3x3 table is inserted
3. Click any cell to start typing
4. Press `Tab` to move to next cell
5. Press `Shift+Tab` to move to previous cell

### Resizing Columns

**Visual resizing (Recommended):**
1. Hover over a column border in the header row
2. Cursor changes to resize cursor
3. Click and drag left or right
4. Column width adjusts in real-time

### Adding Rows and Columns

**Using toolbar dropdown:**
1. Click inside the table
2. Open the table dropdown in toolbar
3. Choose from:
   - Insert row above
   - Insert row below
   - Insert column left
   - Insert column right

**Using right-click menu:**
1. Right-click any cell
2. Choose insert option from context menu

### Removing Rows and Columns

**Using toolbar dropdown:**
1. Click the cell you want to remove
2. Open table dropdown in toolbar
3. Choose "Delete row" or "Delete column"

**Using right-click menu:**
1. Right-click the cell to remove
2. Choose "Delete row" or "Delete column"

### Table Alignment

**Aligning column content:**
1. Click a cell in the column
2. Right-click → Select alignment:
   - Align left
   - Align center
   - Align right
3. Entire column aligns accordingly

### Table Best Practices

- ✅ Keep cell content concise (single line preferred)
- ✅ Use column resizing to fit content
- ✅ Align numbers to the right
- ✅ Align text to the left
- ⚠️ Avoid pressing `Enter` inside cells (creates paragraphs, breaks markdown format)

---

## Images and Media

### Inserting Images

**Method 1: Drag and drop (Recommended)**
1. Drag image file from file explorer or desktop
2. Drop into the editor
3. Choose workspace folder to save image
4. Image inserted automatically with correct path

**Method 2: Using toolbar**
1. Click the image button in toolbar
2. Browse and select image file
3. Choose workspace folder to save
4. Image inserted

### Resizing Images

**Visual resizing:**
1. Click the image to select it
2. Resize handles appear on corners
3. Drag any handle to resize
4. Aspect ratio maintained automatically

**Image metadata:**
- Hover over image to see metadata overlay
- Shows dimensions (width × height)
- Shows file size

### Image Optimization

**Automatic optimization:**
- Images larger than 2MB or 2000px trigger auto-resize dialog
- Choose suggested resolution to optimize
- Reduces file size while maintaining quality

**Best practices:**
- ✅ Use auto-resize for large images
- ✅ Store images in workspace subfolder (e.g., `images/`, `assets/`)
- ✅ Use descriptive file names
- ⚠️ Very large images (>10MB) may take time to process

### Working with Image Paths

**Relative paths (Recommended):**
- Images saved in workspace use relative paths
- Makes documents portable
- Example: `![Image](./images/screenshot.png)`

**Absolute paths:**
- Can use absolute paths if needed
- Less portable between machines
- Example: `![Image](/Users/name/project/image.png)`

---

## Code Blocks

### Creating Code Blocks

**Using toolbar:**
1. Click the code block button (`<>` icon)
2. Empty code block inserted
3. Start typing code
4. Syntax highlighting applied automatically

### Specifying Language

**For proper syntax highlighting:**
1. Toggle to source view (`</>` button)
2. Modify opening fence to include language:
   - ` ```javascript`
   - ` ```python`
   - ` ```bash`
3. Toggle back to WYSIWYG view
4. Code highlighted with language-specific colors

### Supported Languages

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
- And 11+ more!

### Code Block Best Practices

- ✅ Always specify language for syntax highlighting
- ✅ Use inline code (`` `code` ``) for short snippets
- ✅ Use code blocks for multi-line code
- ✅ Use source view for easier editing of complex code

---

## Mermaid Diagrams

### Creating Diagrams from Templates

**Using built-in templates:**
1. Click the Mermaid button (flowchart icon) in toolbar
2. Choose from 15 templates:
   - Flowchart
   - Sequence diagram
   - Class diagram
   - State diagram
   - Entity relationship diagram
   - Gantt chart
   - Pie chart
   - And more!
3. Template inserted with example code
4. Diagram renders immediately

### Editing Diagrams

**Double-click to edit:**
1. Double-click rendered diagram
2. Code editor opens
3. Modify Mermaid code
4. See live preview as you type
5. Click outside to finish editing

**Using source view:**
1. Toggle to source view (`</>` button)
2. Find Mermaid code block (starts with ` ```mermaid`)
3. Edit code directly
4. Toggle back to see rendered diagram

### Mermaid Syntax Quick Reference

**Flowchart example:**
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
```

**Sequence diagram example:**
```mermaid
sequenceDiagram
    Alice->>John: Hello John
    John-->>Alice: Hi Alice
```

**For detailed Mermaid syntax:** See [Mermaid Documentation](https://mermaid.js.org/)

### Diagram Best Practices

- ✅ Start with templates for quick setup
- ✅ Use double-click for visual editing
- ✅ Test complex diagrams in source view
- ✅ Keep diagrams simple and readable

---

## Math Equations

### Inline Math

**Creating inline equations:**
1. Type `$` to start inline math
2. Type your LaTeX equation
3. Type `$` to end inline math
4. Equation renders inline with text

**Example:**
- Type: `The equation $E = mc^2$ is famous`
- Renders: The equation $E = mc^2$ is famous

### Block Math

**Creating block equations:**
1. Type `$$` on its own line
2. Type your LaTeX equation
3. Type `$$` on its own line to close
4. Equation renders centered on its own line

**Example:**
```
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

### Common Math Symbols

- Fractions: `\frac{numerator}{denominator}`
- Square root: `\sqrt{x}`
- Superscript: `x^2`
- Subscript: `x_1`
- Summation: `\sum_{i=1}^{n}`
- Integral: `\int_{a}^{b}`
- Greek letters: `\alpha`, `\beta`, `\gamma`

**For complete LaTeX reference:** See [KaTeX Documentation](https://katex.org/docs/supported.html)

### Math Best Practices

- ✅ Use inline math for short equations
- ✅ Use block math for important/complex equations
- ✅ Edit complex equations in source view
- ✅ Test equations render correctly before exporting

---

## Exporting Documents

### Export to PDF

**Creating a PDF:**
1. Click the export button (download icon) in toolbar
2. Select **"Export to PDF"**
3. Choose save location and file name
4. Click Save
5. PDF created with formatting preserved

**What's included in PDF:**
- All text formatting (bold, italic, etc.)
- Headings with appropriate sizing
- Tables with borders
- Code blocks with syntax highlighting
- Images (local paths)
- Lists and structure

**Known limitations:**
- Remote images (HTTP/HTTPS URLs) may not embed
- Very large images may affect file size
- See [Troubleshooting](Troubleshooting) for issues

### Export to DOCX (Word)

**Creating a Word document:**
1. Click the export button in toolbar
2. Select **"Export to DOCX"**
3. Choose save location and file name
4. Click Save
5. Word document created

**What's included in DOCX:**
- All text formatting
- Headings styled as Word headings
- Tables
- Code blocks (as formatted text)
- Lists
- Basic structure

**Known limitations:**
- Remote images not embedded
- Complex formatting may need adjustment
- Mermaid diagrams may not export correctly

### Export Best Practices

- ✅ Verify content looks correct before exporting
- ✅ Use local image paths for reliable export
- ✅ Download remote images before exporting
- ✅ Test exported file opens correctly
- ✅ Adjust formatting in target application if needed

---

## Tips and Tricks

### Productivity Tips

**Use keyboard shortcuts:**
- `Ctrl+B` / `Cmd+B` for bold
- `Ctrl+I` / `Cmd+I` for italic
- `Ctrl+K` then `Ctrl+L` / `Cmd+K` then `Cmd+L` for link
- `Tab` in lists to indent
- `Shift+Tab` in lists to outdent

**Use document outline:**
- Click headings in sidebar to jump quickly
- Reorganize content by adding/moving headings
- Use outline to verify document structure

**Use source view strategically:**
- For complex LaTeX equations
- For specifying code block languages
- For troubleshooting formatting issues
- For bulk text operations

### Workflow Tips

**Organize images:**
- Create an `images/` or `assets/` folder in workspace
- Save all images there when prompted
- Keeps project organized and portable

**Use templates:**
- Start Mermaid diagrams from templates
- Saves time and ensures correct syntax
- Customize templates for your needs

**Preview before exporting:**
- Review document in WYSIWYG view
- Check images load correctly
- Verify tables align properly
- Then export to PDF/DOCX

### Performance Tips

**For large documents:**
- Split into multiple files if over 10,000 lines
- Use document outline for navigation
- Close unnecessary files to save memory

**For many images:**
- Use auto-resize for images > 2MB
- Compress very large images externally
- Store images in subfolders for organization

### Collaboration Tips

**Sharing with non-technical users:**
- Export to PDF for easy viewing
- Export to DOCX for editing in Word
- Include images in workspace for portability

**Version control (Git):**
- Markdown files work great with Git
- Commit image folders too
- Use meaningful commit messages
- Review diffs easily in source view

---

## Getting Help

### Additional Resources

- **[Features](Features)** - Full feature list and details
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** - Complete shortcuts reference

### Support Channels

- **[GitHub Issues](https://github.com/concretios/markdown-for-humans/issues)** - Report bugs
- **[GitHub Discussions](https://github.com/concretios/markdown-for-humans/discussions)** - Ask questions
- **Community** - Share tips and tricks

---

**[← Back to Home](Home)** | **[Features →](Features)** | **[Troubleshooting →](Troubleshooting)**
