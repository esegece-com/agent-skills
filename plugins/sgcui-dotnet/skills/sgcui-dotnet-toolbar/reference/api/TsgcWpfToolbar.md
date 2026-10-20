# TsgcWpfToolbar

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Wpf
host: Wpf
delphi: TsgcVCLToolbar, TsgcFMXToolbar (unit sgcToolbar_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfToolbar x:Name="WpfToolbar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfToolbar` |
| `ButtonSizeProperty` | `int` | `TsgcWpfToolbar` |
| `PaddingProperty` | `int` | `TsgcWpfToolbar` |
| `ShowCaptionsProperty` | `bool` | `TsgcWpfToolbar` |
| `SpacingProperty` | `int` | `TsgcWpfToolbar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfToolbar` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ButtonSize { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` |
| `TsgcToolbarItems Items { get; }` | [TsgcToolbarItems](../types/TsgcToolbarItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcToolbarModel Model { get; }` | [TsgcToolbarModel](../types/TsgcToolbarModel.md) |
| `TsgcToolbarItemEvent OnItemClick { get; set; }` | [TsgcToolbarItemEvent](../types/TsgcToolbarItemEvent.md) |
| `ContextMenu OverflowMenu { get; }` | `ContextMenu` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `int Spacing { get; set; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickItem(int aIndex)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `int ItemAtPos(double X, double Y)` | `int` |
| `Rect ItemRect(int aIndex)` | `Rect` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `Rect OverflowRect()` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void UpdateCommands()` | `void` |

