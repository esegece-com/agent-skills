# TsgcWpfRibbonTitleBarQAT

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Wpf
host: Wpf

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfRibbonTitleBarQAT x:Name="WpfRibbonTitleBarQAT1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint FrameCount { get; }` | `uint` |
| `string HintText { get; }` | `string` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfRibbon Ribbon { get; }` | `TsgcWpfRibbon` |
| `TsgcWpfRibbonWindow RibbonWindow { get; }` | [TsgcWpfRibbonWindow](../types/TsgcWpfRibbonWindow.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickAt(double X, double Y)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `bool FrameHitTest(int aX, int aY)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcRibbonHit HitAtPos(double X, double Y)` | [TsgcRibbonHit](../types/TsgcRibbonHit.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `double PreferredWidth()` | `double` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `double RowTop()` | `double` |

