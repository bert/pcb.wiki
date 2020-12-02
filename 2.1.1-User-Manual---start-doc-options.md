## start-doc options

| ID | Option |
|----|--------|
|  1 | General Options |
|  2 | General GUI Options |
|  3 | Colors |
|  4 | Layer Names |
|  5 | Paths |
|  5 | Sizes |
|  6 | Commands |
|  7 | DRC Options |

### GUIs

| ID | Option | File |
|----|--------|------|
| 21 | GTK+ GUI Options | src/hid/gtk/gui-top-window.c |
| 22 | lesstif GUI Options | src/hid/lesstif/main.c |
| 23 | lessGTK+ GUI Options | src/hid/lessgtk/gui-top-window.c |

### Exporters

| ID | Option | File |
|----|--------|------|
| 80 | BOM Creation | src/hid/bom/bom.c |
| 81 | XML Options | src/hid/xml/xml.c (Work In Progress) |
| 82 | BOM MarkDown format | src/hid/bom_md/bom_md.c (Work In Progress) |
| 83 | verilog-AMS export | src/hid/vams/vams.c (not started) |
| 84 |  |  |
| 85 | G-code Options | src/hid/gcode/gcode.c |
| 86 |  |  |
| 87 |  |  |
| 88 |  |  |
| 89 |  |  |
| 90 | Gerber Export | src/hid/gerber/gerber.c |
| 91 | Postscript Export | src/hid/ps/ps.c |
| 92 | Encapsulated Postscript Export | src/hid/ps/eps.c |
| 93 | PNG Options | src/hid/png/png.c |
| 94 | Nelma Options | src/hid/nelma/nelma.c |
| 95 | IPC-D-356 Netlist Export | src/hid/ipcd356/ipcd356.c |
| 96 | Gsvit Options | src/hid/gsvit/gsvit.c |
| 97 | DXF Export | src/hid/dxf/dxf.c (Work In Progress) |
| 98 | lpr Printing Options | src/hid/lpr/lpr.c |
| 99 | pcbshopper.com RFQ | src/hid/shopper/shopper.c (Work In Progress) |


## start-doc actions

src/hid/common/actions.c:/* %start-doc actions 00macros
src/hid/common/actions.c:/* %start-doc actions PCBChanged
src/hid/common/actions.c:/* %start-doc actions RouteStylesChanged
src/hid/common/actions.c:/* %start-doc actions NetlistChanged
src/hid/common/actions.c:/* %start-doc actions LayersChanged
src/hid/common/actions.c:/* %start-doc actions LibraryChanged
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Zoom
src/hid/gtk/gtkhid-main.c:/* %start-doc actions About
src/hid/gtk/gtkhid-main.c:/* %start-doc actions GetXY
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Save
src/hid/gtk/gtkhid-main.c:/* %start-doc actions SwapSides
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Print
src/hid/gtk/gtkhid-main.c:/* %start-doc actions PrintCalibrate
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Center
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Cursor
src/hid/gtk/gtkhid-main.c:/* %start-doc actions DoWindows
src/hid/gtk/gtkhid-main.c:/* %start-doc actions SetUnits
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Pan
src/hid/gtk/gtkhid-main.c:/* %start-doc actions Popup
src/hid/gtk/gtkhid-main.c:/* %start-doc actions ImportGUI
src/hid/gtk/gui-top-window.c:/* %start-doc actions ToggleView
src/hid/gtk/gui-top-window.c:/* %start-doc actions SelectLayer
src/hid/gtk/gui-top-window.c:/* %start-doc actions AdjustStyle
src/hid/gtk/gui-top-window.c:/* %start-doc actions EditLayerGroups
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Zoom
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions About
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions GetXY
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Save
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions SwapSides
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Print
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions PrintCalibrate
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Center
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Cursor
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions DoWindows
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions SetUnits
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Pan
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions Popup
src/hid/lessgtk/gtkhid-main.c:/* %start-doc actions ImportGUI
src/hid/lessgtk/gui-top-window.c:/* %start-doc actions ToggleView
src/hid/lessgtk/gui-top-window.c:/* %start-doc actions SelectLayer
src/hid/lessgtk/gui-top-window.c:/* %start-doc actions AdjustStyle
src/hid/lessgtk/gui-top-window.c:/* %start-doc actions EditLayerGroups
src/hid/lesstif/dialogs.c:/* %start-doc actions Load
src/hid/lesstif/dialogs.c:/* %start-doc actions LoadVendor
src/hid/lesstif/dialogs.c:/* %start-doc actions Save
src/hid/lesstif/dialogs.c:/* %start-doc actions PromptFor
src/hid/lesstif/dialogs.c:/* %start-doc actions DoWindows
src/hid/lesstif/dialogs.c:/* %start-doc actions About
src/hid/lesstif/dialogs.c:/* %start-doc actions Print
src/hid/lesstif/dialogs.c:/* %start-doc actions PrintCalibrate
src/hid/lesstif/dialogs.c:/* %start-doc actions Export
src/hid/lesstif/dialogs.c:/* %start-doc actions AdjustSizes
src/hid/lesstif/dialogs.c:/* %start-doc actions EditLayerGroups
src/hid/lesstif/dialogs.c:/* %start-doc actions ImportGUI
src/hid/lesstif/library.c:/* %start-doc actions LibraryShow
src/hid/lesstif/main.c:/* %start-doc actions SetUnits
src/hid/lesstif/main.c:/* %start-doc actions Zoom
src/hid/lesstif/main.c:/* %start-doc actions SwapSides
src/hid/lesstif/main.c:/* %start-doc actions Command
src/hid/lesstif/main.c:/* %start-doc actions Benchmark
src/hid/lesstif/main.c:/* %start-doc actions Cursor
src/hid/lesstif/menu.c:/* %start-doc actions GetXY
src/hid/lesstif/menu.c:/* %start-doc actions Debug
src/hid/lesstif/menu.c:/* %start-doc actions DebugXY
src/hid/lesstif/menu.c:/* %start-doc actions Return
src/hid/lesstif/menu.c:/* %start-doc actions DumpKeys
src/hid/lesstif/menu.c:/* %start-doc actions SelectLayer
src/hid/lesstif/menu.c:/* %start-doc actions ToggleView
src/hid/lesstif/netlist.c:/* %start-doc actions NetlistShow
src/hid/lesstif/styles.c:/* %start-doc actions AdjustStyle

### corrections / todo

The GUI action Scroll is not documented in the user manual

src/hid/gtk/gtkhid-main.c:/* % start-doc actions Scroll --> remove white space
src/hid/lessgtk/gtkhid-main.c:/* % start-doc actions Scroll --> remove white space

note: removing the white space breaks building the user manual.



