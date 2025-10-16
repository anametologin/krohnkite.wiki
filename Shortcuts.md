### Krohnkite Meta Shortcut
| Shortcut name         | Default shortcut | Krohnkite version   | 
| :---                  | :---:            | :---                | 
| KrohnkiteMeta         |                  | >= 0.9.10.0         |

Enable (or toggle) Meta Mode. Allows you to use some Krohnkite [Krohnkite Meta shortcuts](#krohnkite-meta-shortcuts) that don't have a KDE keyboard shortcut. You can remap Krohnkite shortcuts also. Configuration format, on every line: `firstShortcutName=secondShortcutName` where `firstShortcutName` - that what user press after Meta Mode is on(cannot be a [meta](#krohnkite-meta-shortcuts) shortcut), `secondShortcutName` - that what shortcut will run(cannot be [layout](#layout-dependent-shortcuts) shortcut).
#### Default Krohnkite Meta Settings:
```
RaiseSurfaceCapacity=ResetSurfaceCapacity
```
### Directional Shortcuts

| Shortcut name         | Key Mode         |Default shortcut | Description   | 
| :---                  | :---:            | :---:           | :---          | 
| FocusNext             |  `dwm`           | `Meta+.`        | Focus Next Window in [stackingOrder](https://develop.kde.org/docs/plasma/kwin/api/#read-only-properties-1)|
| FocusPrev             | `dwm`            | `Meta+,`        | Focus Previous Window in [stackingOrder](https://develop.kde.org/docs/plasma/kwin/api/#read-only-properties-1)|
| DWMLeft               | `dwm`            | `Meta+h`        |Left window focus|
| DWMRight              | `dwm`            | `Meta+l`        |Right window focus|
| FocusNext             |  `dwm`           | `Meta+.`        | Focus Next Window in [stackingOrder](https://develop.kde.org/docs/plasma/kwin/api/#read-only-properties-1)|
| ShiftUp               | `dwm`            | `Meta+Shift+k`  | Move Next Window in [stackingOrder](https://develop.kde.org/docs/plasma/kwin/api/#read-only-properties-1)|
| ShiftDown             | `dwm`            | `Meta+Shift+j`  | Move Previous Window in [stackingOrder](https://develop.kde.org/docs/plasma/kwin/api/#read-only-properties-1)|
| FocusUp               | `focus`          | `Meta+.`        | Window focus at the top |
| FocusDown             | `focus`          | `Meta+,`        | Window focus at the bottom|
| FocusLeft             | `focus`          | `Meta+h`        |Left window focus|
| FocusRight            | `focus`          | `Meta+l`        |Right window focus|
| SwapUp                | `focus`          | `Meta+Shift+k`  |Move the window to the top|
| SwapDown              | `focus`          | `Meta+Shift+j`  |Move the window to the bottom|
| SwapLeft              | `focus`          | `Meta+Shift+h`  |Move the window to the left|
| SwapRight             | `focus`          | `Meta+Shift+l`  |Move the window to the right|

### Resizing shortcuts

| Shortcut name         | Default shortcut | Description   | 
| :---                  | :---:            | :---           | 
| GrowWidth             | `Meta+Ctrl+l`    | Increases the width of the active window              |
| GrowHeight            | `Meta+Ctrl+j`    | Increases the height of the active window              |
| ShrinkWidth           | `Meta+Ctrl+h`    | Decreases the width of the active window             |
| ShrinkHeight          | `Meta+Ctrl+k`    | Decreases the height of the active window             |

### Tile shortcuts

| Shortcut name         | Default shortcut | Description   | 
| :---                  | :---:            | :---           | 
| ToggleFloat           | `Meta+f`         | Toggle the window to/from float state              |
| ToggleFloatAll        | `Meta+Shift+f`   | Toggle all windows on the surface  to/from float state              |

### Layout dependent shortcuts

For a description, see the documentation for each layout (when I write it).

| Shortcut name         | Default shortcut | 
| :---                  | :---:            | 
| Increase              | `Meta+i`         | 
| Decrease              | `Meta+d`         | 
| SetMaster             | `Meta+Return`    | 
| Rotate                | `Meta+r`         |
| RotatePart            | `Meta+Shift+r`   |

### Switch layout shortcuts

| Shortcut name         | Default shortcut | Description   | 
| :---                  | :---:            | :---           | 
| NextLayout            | `Meta+\`         | Switch to the next layout in a configurable layout order         |
| PreviousLayout        | `Meta+|`         | Switch to the previous layout in a configurable layout order         |
| PreviousLayout        | `Meta+|`         | Switch to the previous layout in a configurable layout order         |
| TileLayout            | `Meta+t`         | Switch to Tile layout         |
| MonocleLayout         | `Meta+m`         | Switch to Monocle layout         |
| TreeColumnLayout      |                  | Switch to Tree Column layout         |
| SpreadLayout          |                  | Switch to Spread layout         |
| StairLayout           |                  | Switch to Stair layout         |
| FloatingLayout        |                  | Switch to Floating layout         |
| QuarterLayout         |                  | Switch to Quarter layout         |
| StackedLayout         |                  | Switch to Stacked layout         |
| BTreeLayout           |                  | Switch to Binary Tree layout         |
| SpiralLayout          |                  | Switch to Spiral layout         |
| ColumnsLayout         |                  | Switch to Columns layout         |

### Dock shortcuts

| Shortcut name         | Default shortcut | Description   | 
| :---                  | :---:            | :---           | 
| ToggleDock            |                  | Toggle the window to/from dock         |

### Surface shortcuts 

| Shortcut name         | Default shortcut | Description   | 
| :---                  | :---:            | :---           | 
| RaiseSurfaceCapacity  |                  | Raise capacity on active screen surface         |
| LowerSurfaceCapacity  |                  | Lower capacity on active screen surface         |

### Krohnkite Meta shortcuts 

All these shortcuts haven't KDE shortcut. Only way to call them is configure it in [Krohnkite Meta](#krohnkite-meta-shortcut)

| Shortcut name             | Default shortcut in `Krohnkite Meta Mode` | Description   | 
| :---                      | :---:                             | :---           | 
| MetaResetSurfaceCapacity  | `RaiseSurfaceCapacity` shortcut   | Makes unlimited capacity on active screen surface         |
| MetaFocusLeft             | `FocusLeft` shortcut              | Using the settings, you can configure different focus behavior. For example, to only focus floating windows. By default, this meta shortcut focus  monitors and virtual desktops.       |
| MetaFocusRight             | `FocusRight` shortcut              | Using the settings, you can configure different focus behavior. For example, to only focus floating windows. By default, this meta shortcut focus  monitors and virtual desktops.     |
| MetaFocusUp             | `FocusUp` shortcut              | Using the settings, you can configure different focus behavior. For example, to only focus floating windows. By default, this meta shortcut focus  monitors and virtual desktops.      |
| MetaFocusDown             | `FocusDown` shortcut              | Using the settings, you can configure different focus behavior. For example, to only focus floating windows. By default, this meta shortcut focus  monitors and virtual desktops.       |
