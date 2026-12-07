# TsgcWpfLayoutControl

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Wpf
host: Wpf
delphi: TsgcVCLLayoutControl, TsgcFMXLayoutControl (unit sgcEditors_VCL_Layout)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfLayoutControl x:Name="WpfLayoutControl1" />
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
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) |
| `TsgcLayoutEngine Engine { get; }` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) |
| `double MaxScrollY { get; }` | `double` |
| `TsgcLayoutModel Model { get; }` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) |
| `int Padding { get; set; }` | `int` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `LayoutChanged` | `EventHandler` |
| `TabChanged` | `EventHandler<TsgcWpfLayoutTabChangeEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWpfLayoutItem AddControl(UIElement aControl, string aCaption, TsgcLayoutItem aParent)` | [TsgcWpfLayoutItem](../types/TsgcWpfLayoutItem.md) |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](../types/TsgcLayoutItem.md) |
| `void HideItem(string aName)` | `void` |
| `TsgcWpfLayoutItem ItemOfControl(UIElement aControl)` | [TsgcWpfLayoutItem](../types/TsgcWpfLayoutItem.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `void RefreshLayout()` | `void` |
| `void RenderTo(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ScrollInView(UIElement aControl)` | `void` |
| `void ShowItem(string aName)` | `void` |

