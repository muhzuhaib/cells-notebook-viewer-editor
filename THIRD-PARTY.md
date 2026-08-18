# Third-party dependencies

**Cells - Notebook Viewer and Editor**, version 2026.1.0

## There are none

**Cells bundles no third-party code.** The distributed plugin archive contains exactly one jar, and
that jar contains only the plugin's own classes, its icons and its message bundle. Nothing is shaded
in, nothing is repackaged, and no library is redistributed.

This is not an assertion made from the build file. It was checked by listing the contents of the
archive that is uploaded:

```
cells-2026.1.0.zip
└── cells/lib/cells-2026.1.0.jar
    ├── com/zuhaibzahid/cells/**   (97 classes, all our own)
    ├── META-INF/plugin.xml
    ├── META-INF/MANIFEST.MF
    ├── META-INF/com.zuhaibzahid_cells.kotlin_module
    ├── icons/cells.svg
    ├── icons/cells_dark.svg
    └── messages/CellsBundle.properties
```

## What it uses instead

Cells runs on what the JetBrains IDE already ships, and takes nothing of its own along:

| Used at runtime | Where it comes from |
| --- | --- |
| The IntelliJ Platform API | The IDE you install the plugin into |
| The Kotlin standard library | The IntelliJ Platform, which bundles it |
| Jackson, for reading and writing the notebook's JSON | The IntelliJ Platform, which bundles it |

Those components are governed by JetBrains' own terms and by the licences JetBrains distributes them
under. The plugin declares a dependency on `com.intellij.modules.platform` and on nothing else, which
is also why it installs in every IntelliJ-based IDE rather than only in the ones that carry a
particular language plugin.

## Why the plugin is small

The plugin archive is about 190 KB. That is the whole of it. A notebook is a JSON file, and reading
one needs no format library, no compression codec and no runtime, so none is carried.

## Trademarks

Jupyter and the Jupyter logo are trademarks of NumFOCUS. Python is a trademark of the Python Software
Foundation. Julia is a trademark of NumFOCUS. JetBrains, IntelliJ IDEA and PyCharm are trademarks of
JetBrains s.r.o. This plugin is not affiliated with, endorsed by or sponsored by any of them, and
uses those names only to describe what it is compatible with.
