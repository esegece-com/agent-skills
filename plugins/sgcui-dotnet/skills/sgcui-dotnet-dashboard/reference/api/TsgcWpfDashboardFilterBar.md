# TsgcWpfDashboardFilterBar

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Wpf
host: Wpf

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDashboardFilterBar x:Name="WpfDashboardFilterBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int ChipCount { get; }` | `int` |
| `TsgcWpfDashboard Dashboard { get; }` | `TsgcWpfDashboard` |
| `int FocusIndex { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWpfDashboardFilterChip Chips(int aIndex)` | [TsgcWpfDashboardFilterChip](../types/TsgcWpfDashboardFilterChip.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void RemoveChip(int aIndex)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

