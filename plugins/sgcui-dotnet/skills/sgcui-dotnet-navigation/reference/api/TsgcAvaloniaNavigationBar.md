# TsgcAvaloniaNavigationBar

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationBar, TsgcFMXNavigationBar (unit sgcNavigation_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNavigationBar x:Name="AvaloniaNavigationBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaNavigationBar` |
| `AllowMultiExpandProperty` | `bool` | `TsgcAvaloniaNavigationBar` |
| `AnimateCollapseProperty` | `bool` | `TsgcAvaloniaNavigationBar` |
| `CollapsedProperty` | `bool` | `TsgcAvaloniaNavigationBar` |
| `CollapsedWidthProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `ExpandedWidthProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `FilterModeProperty` | `TsgcNavigationFilterMode` | `TsgcAvaloniaNavigationBar` |
| `FilterProperty` | `string` | `TsgcAvaloniaNavigationBar` |
| `GroupHeightProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `IndentProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `ItemHeightProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `ModeProperty` | `TsgcNavigationMode` | `TsgcAvaloniaNavigationBar` |
| `SearchPlaceholderProperty` | `string` | `TsgcAvaloniaNavigationBar` |
| `SelectedIndexProperty` | `int` | `TsgcAvaloniaNavigationBar` |
| `ShowMenuButtonProperty` | `bool` | `TsgcAvaloniaNavigationBar` |
| `ShowSearchProperty` | `bool` | `TsgcAvaloniaNavigationBar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNavigationBar` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowMultiExpand { get; set; }` | `bool` |
| `bool AnimateCollapse { get; set; }` | `bool` |
| `bool Collapsed { get; set; }` | `bool` |
| `int CollapsedWidth { get; set; }` | `int` |
| `int ExpandedWidth { get; set; }` | `int` |
| `string Filter { get; set; }` | `string` |
| `TsgcNavigationFilterMode FilterMode { get; set; }` | [TsgcNavigationFilterMode](../types/TsgcNavigationFilterMode.md) |
| `uint FrameCount { get; }` | `uint` |
| `int GroupHeight { get; set; }` | `int` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `int Indent { get; set; }` | `int` |
| `int ItemHeight { get; set; }` | `int` |
| `TsgcNavigationItems Items { get; }` | [TsgcNavigationItems](../types/TsgcNavigationItems.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcNavigationMode Mode { get; set; }` | [TsgcNavigationMode](../types/TsgcNavigationMode.md) |
| `TsgcNavigationModel Model { get; }` | [TsgcNavigationModel](../types/TsgcNavigationModel.md) |
| `TsgcUINotifyEvent OnCollapsedChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcNavigationItemEvent OnItemClick { get; set; }` | [TsgcNavigationItemEvent](../types/TsgcNavigationItemEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int ScrollY { get; }` | `int` |
| `string SearchPlaceholder { get; set; }` | `string` |
| `int SelectedIndex { get; set; }` | `int` |
| `bool ShowMenuButton { get; set; }` | `bool` |
| `bool ShowSearch { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool HitTest(Point point)` | `bool` |
| `int ItemAtPos(double X, double Y, out TsgcNavigationPart aPart)` | `int` |
| `int ItemAtPos(double X, double Y)` | `int` |
| `Rect ItemRect(int aIndex)` | `Rect` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ScrollIntoView(int aIndex)` | `void` |
| `void UpdateCommands()` | `void` |

