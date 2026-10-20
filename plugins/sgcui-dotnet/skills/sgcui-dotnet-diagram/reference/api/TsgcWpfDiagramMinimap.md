# TsgcWpfDiagramMinimap

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.Wpf
host: Wpf
delphi: TsgcVCLDiagramMinimap, TsgcFMXDiagramMinimap (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDiagramMinimap x:Name="WpfDiagramMinimap1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDiagramMinimapModel Model { get; }` | [TsgcDiagramMinimapModel](../types/TsgcDiagramMinimapModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfDiagramView View { get; set; }` | `TsgcWpfDiagramView` |

## Methods

| Method | Returns |
| --- | --- |
| `string AccessibleText()` | `string` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

