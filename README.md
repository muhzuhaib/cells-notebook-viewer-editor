# Cells - Notebook Viewer and Editor

Support, documentation and legal documents for the **Cells** plugin for JetBrains IDEs.

**[Get it on the JetBrains Marketplace](https://plugins.jetbrains.com/plugin/33637-cells--notebook-viewer-and-editor)**

This repository holds documentation, not source code. It exists so that the plugin has a public place
for bug reports, questions and its legal documents.

---

## What Cells does

Cells opens a Jupyter notebook inside the JetBrains IDE you already use. It reads, shows and edits
`.ipynb` files, and it depends only on the IntelliJ platform, so it installs in every JetBrains IDE
including the Community editions. It reads the notebook's own metadata rather than talking to a
kernel, so nothing has to be installed or running for a notebook to open.

- **Your file comes back the way you left it.** Saving writes the notebook exactly the way Jupyter
  writes one, byte for byte, so a one word change is a one line diff and code review still works.
  Cell metadata written by other tools, attachments, outputs and the notebook's own kernel
  information are copied across untouched. The file on disk is replaced only after the whole new
  version has been written beside it, so a failed save leaves your notebook exactly as it was.
- **The notebook is coloured even where your IDE has no plugin for the language.** When the IDE has a
  highlighter for the notebook's language it is used, so a notebook in PyCharm looks like PyCharm.
  When it does not, Cells colours the code itself: Python is coloured in an IDE with no Python
  plugin, and Julia in an IDE that has no Julia plugin at all.
- **Outputs are shown, not printed as JSON.** Plots and images are drawn and scaled to the width of
  the tab. Printed output is text you can select and copy. A traceback reads as lines in your colour
  scheme's error colour, with the terminal colour codes IPython writes into it taken out. An output
  in a format this version cannot draw is named honestly instead of being dropped without a word.
- **Editing a notebook is ordinary IDE editing.** Insert, delete, move and retype cells, and clear
  the outputs of one cell or of the whole notebook, from the toolbar, the right click menu or the
  keyboard. Every one of those is a single step on the IDE's own undo stack, in the order things
  happened, alongside the typing inside the cells. Changing a cell's type when it would lose
  something asks first, and one undo puts all of it back.
- **Large notebooks open now, not eventually.** A cell's editor and its outputs are built as the cell
  comes near the screen, with the room they need reserved first, so a notebook opens in about the
  same time whatever its length and nothing jumps as you scroll.
- **It follows your theme.** Everything inside the notebook takes its colours from your editor colour
  scheme, and changing your theme restyles a notebook that is already open.

## Getting started

1. **Install and restart.** Cells adds no tool windows. It registers itself for `.ipynb` files and
   nothing else.
2. **Open a notebook.** Double click any `.ipynb` file in the Project tree. It opens as a column of
   cells, each with its execution prompt, its text, and the output of the last run underneath it.
3. **Edit a cell.** Click into it and type. It is a real IDE editor, with the IDE's own undo.
4. **Change the notebook's shape.** Insert, delete, move and retype cells from the toolbar above the
   notebook or from the right click menu. **Clear All Outputs** is there too, which is the usual
   thing to want before committing a notebook.
5. **Save** with `Ctrl+S`, or File then Save All. Closing a tab with unsaved changes asks first.

## Known limits, stated up front

These are listed here for the same reason they are on the Marketplace page: a limit you discover for
yourself is a bad surprise, and the same limit stated in advance is a roadmap.

- **Cells does not run code.** There is no kernel and there will not be one. It reads, shows and
  edits the notebook file, and shows the output of whatever last ran it. If you need to execute
  cells, you need a tool that runs a kernel, and this is not one.
- **Notebook format 4 only.** A notebook written in format 3, which Jupyter replaced in 2015, is
  refused with the command that converts it rather than opened and misread.
- **Markdown is coloured, not rendered.** A markdown cell is shown as markdown source with
  highlighting, the way it is when you are editing it.
- **HTML output is shown as text.** Rendering arbitrary HTML means shipping a browser engine, and
  doing it halfway turns a data frame into a wall of tags.
- **Only local files.**
- **A read-only file cannot be edited**, and a banner says so before you type into it rather than
  letting the save fail.
- **Updating the plugin needs an IDE restart** to take effect.

## Reporting a problem

Please open an [issue](../../issues). Questions and ideas are welcome in
[Discussions](../../discussions).

**Please do not attach a notebook containing real data.** Notebooks carry outputs, and an output is
very often a table of real records or a plot of them. A cut down notebook that still shows the
problem, or a screenshot with the values blanked, is almost always enough to reproduce it.

## Compatibility

Compatibility is treated as a feature rather than as maintenance. Each new JetBrains major release is
added to the verification list the day it ships. This version is verified against IntelliJ IDEA
2025.2, 2025.3 and 2026.2, and it depends only on the platform, so it installs in every
IntelliJ-based IDE.

## Documents

- [End User Licence Agreement](EULA.md)
- [Privacy Policy](PRIVACY.md)
- [Third-party dependencies and their licences](THIRD-PARTY.md)

## Privacy, in one line

The plugin collects nothing. No telemetry, no analytics, no crash reporting, and no network
communication of its own. Your notebooks never leave your machine. See the
[Privacy Policy](PRIVACY.md).
