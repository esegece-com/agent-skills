# TsgcWinFormsDiagramMinimap

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.WinForms
host: WinForms
delphi: TsgcVCLDiagramMinimap, TsgcFMXDiagramMinimap (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramMinimap (unit sgcDiagram_VCL) shows an overview of the whole diagram of a TsgcVCLDiagramView, with the visible part of the view as a rectangle. A click or a drag pans the view, the mouse wheel and the plus and minus keys zoom it, and the arrow keys pan it. The minimap is part of every edition.

### .NET

The .NET hosts have their own minimap control: TsgcWinFormsDiagramMinimap, TsgcWpfDiagramMinimap and TsgcAvaloniaDiagramMinimap, each with a View of the view class of its framework.

### Example

```csharp
using esegece.sgcDiagram;

public static class MinimapSample
{
    // WPF: the minimap is placed in the XAML or added to a panel
    public static TsgcWpfDiagramMinimap Create(TsgcWpfDiagramView aView)
    {
        var oMinimap = new TsgcWpfDiagramMinimap { Width = 220, Height = 160 };
        oMinimap.View = aView;
        return oMinimap;
    }
}
```

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcDiagramMinimapModel Model { get; }` | [TsgcDiagramMinimapModel](../types/TsgcDiagramMinimapModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWinFormsDiagramView View { get; set; }` | `TsgcWinFormsDiagramView` |

## Methods

| Method | Returns |
| --- | --- |
| `string AccessibleText()` | `string` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

