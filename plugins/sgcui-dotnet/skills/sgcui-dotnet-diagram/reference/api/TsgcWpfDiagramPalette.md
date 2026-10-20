# TsgcWpfDiagramPalette

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.Wpf
host: Wpf
delphi: TsgcVCLDiagramPalette, TsgcFMXDiagramPalette (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDiagramPalette x:Name="WpfDiagramPalette1" />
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
| `uint OverlayFrameCount { get; }` | `uint` |
| `TextBox SearchBox { get; }` | `TextBox` |
| `string SearchText { get; set; }` | `string` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcWpfDiagramView View { get; set; }` | `TsgcWpfDiagramView` |

## Events

| Event | Handler |
| --- | --- |
| `OnItemClick` | [TsgcDiagramPaletteItemEvent](../types/TsgcDiagramPaletteItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void LoadDefaultItems()` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

