# TsgcAvaloniaDashboardFilterBar

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboardFilterBar x:Name="AvaloniaDashboardFilterBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int ChipCount { get; }` | `int` |
| `TsgcAvaloniaDashboard Dashboard { get; }` | `TsgcAvaloniaDashboard` |
| `int FocusIndex { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaDashboardFilterChip Chips(int aIndex)` | [TsgcAvaloniaDashboardFilterChip](../types/TsgcAvaloniaDashboardFilterChip.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void RemoveChip(int aIndex)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

