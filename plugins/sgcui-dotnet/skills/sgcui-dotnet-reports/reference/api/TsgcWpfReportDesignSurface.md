# TsgcWpfReportDesignSurface

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Wpf
host: Wpf

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"

<sgc:TsgcWpfReportDesignSurface x:Name="WpfReportDesignSurface1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIReportDesignAccProvider AccessibilityProvider { get; }` | [TsgcUIReportDesignAccProvider](../types/TsgcUIReportDesignAccProvider.md) |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `double Scale { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

