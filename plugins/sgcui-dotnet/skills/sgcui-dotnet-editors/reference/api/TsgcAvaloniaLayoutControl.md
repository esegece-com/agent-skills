# TsgcAvaloniaLayoutControl

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLLayoutControl, TsgcFMXLayoutControl (unit sgcEditors_VCL_Layout)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaLayoutControl x:Name="AvaloniaLayoutControl1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlignCaptions { get; set; }` | `bool` |
| `bool AutoScroll { get; set; }` | `bool` |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) |
| `int CaptionSpacing { get; set; }` | `int` |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `TsgcLayoutEngine Engine { get; }` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) |
| `uint FrameCount { get; }` | `uint` |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxScrollY { get; }` | `double` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `LayoutChanged` | `EventHandler` |
| `TabChanged` | [TsgcAvaloniaLayoutTabChangeEvent](../types/TsgcAvaloniaLayoutTabChangeEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaLayoutItem AddControl(Control aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcAvaloniaLayoutItem](../types/TsgcAvaloniaLayoutItem.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void HideItem(string aName)` | `void` |
| `bool HitTest(Point point)` | `bool` |
| `TsgcAvaloniaLayoutItem ItemOfControl(Control aControl)` | [TsgcAvaloniaLayoutItem](../types/TsgcAvaloniaLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void RefreshLayout()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void ScrollInView(Control aControl)` | `void` |
| `bool SelectTab(TsgcLayoutItem aTabs, int aTab)` | `bool` |
| `void ShowItem(string aName)` | `void` |

