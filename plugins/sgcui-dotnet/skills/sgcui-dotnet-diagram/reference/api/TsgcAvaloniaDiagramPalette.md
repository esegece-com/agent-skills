# TsgcAvaloniaDiagramPalette

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.Avalonia
host: Avalonia
delphi: TsgcVCLDiagramPalette, TsgcFMXDiagramPalette (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramPalette (unit sgcDiagram_VCL) shows the shapes the user can add to a TsgcVCLDiagramView, by click or by drag and drop.

### Items

| TsgcDiagramPaletteItem | Meaning |
| --- | --- |
| Category, Caption | The group header and the text under the icon. |
| Shape, Width, Height, Text, Style, PathData | The node the item creates (PathData for dgsPath, in a 0..100 box). |
| Fragment | A JSON fragment, as returned by Diagram.CopySelection. An item with a fragment drops the whole fragment. |
| Payload | Read only. The JSON dropped by the item. |

### Notes

- A click on an item sets the Tool of the view to dgtShape and its ShapeTool to the shape of the item; a click or a drag on the view then creates the node, and Esc goes back to dgtSelect. A fragment item is only placed by drag and drop.
- Dragging an item onto the view shows a preview and drops the node, or the fragment, at the pointer as one undo step. The payload never goes through the system clipboard.
- Items.AddShape(aCategory, aCaption, aShape, aWidth, aHeight, aText) and Items.AddFragment(aCategory, aCaption, aFragment) add items in code. LoadDefaultItems restores the default items.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDiagramPalette x:Name="AvaloniaDiagramPalette1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `string DragPayload { get; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `int IconSize { get; set; }` | `int` |
| `TsgcDiagramPaletteItems Items { get; set; }` | [TsgcDiagramPaletteItems](../types/TsgcDiagramPaletteItems.md) |
| `string[] Libraries { get; set; }` | `string[]` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDiagramPaletteModel Model { get; }` | [TsgcDiagramPaletteModel](../types/TsgcDiagramPaletteModel.md) |
| `TsgcDiagramPaletteItemEvent OnItemClick { get; set; }` | [TsgcDiagramPaletteItemEvent](../types/TsgcDiagramPaletteItemEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TextBox SearchBox { get; }` | `TextBox` |
| `string SearchText { get; set; }` | `string` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcAvaloniaDiagramView View { get; set; }` | `TsgcAvaloniaDiagramView` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `void LoadDefaultItems()` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

