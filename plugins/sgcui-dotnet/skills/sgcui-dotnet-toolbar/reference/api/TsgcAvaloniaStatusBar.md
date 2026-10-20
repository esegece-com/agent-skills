# TsgcAvaloniaStatusBar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLStatusBar, TsgcFMXStatusBar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaStatusBar x:Name="AvaloniaStatusBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaStatusBar` |
| `SizeGripProperty` | `bool` | `TsgcAvaloniaStatusBar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaStatusBar` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcStatusBarModel Model { get; }` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) |
| `TsgcStatusBarPanelEvent OnPanelClick { get; set; }` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcStatusBarPanels Panels { get; }` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) |
| `bool SizeGrip { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect GripRect()` | `Rect` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `int PanelAtPos(double X, double Y)` | `int` |
| `Rect PanelRect(int aIndex)` | `Rect` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetIndicator(int aIndex, TsgcStatusIndicatorState aState)` | `void` |
| `void SetPanelText(int aIndex, string aText)` | `void` |
| `void SetPanelVisible(int aIndex, bool aValue)` | `void` |
| `void SetProgress(int aIndex, int aValue)` | `void` |

