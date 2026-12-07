# TsgcAvaloniaCodeFindBar

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit.Avalonia
host: Avalonia

Add `using esegece.sgcRichEdit;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaCodeFindBar x:Name="AvaloniaCodeFindBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TextBox FindEdit { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `double OriginX { get; }` | `double` |
| `double OriginY { get; }` | `double` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TextBox ReplaceEdit { get; }` | `TextBox` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcCodeFindBarView View { get; }` | [TsgcCodeFindBarView](../types/TsgcCodeFindBarView.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Click(TsgcCodeFindBarPart aPart)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void HideBar()` | `void` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void Reposition()` | `void` |
| `void ShowMode(TsgcCodeFindBarMode aMode)` | `void` |

