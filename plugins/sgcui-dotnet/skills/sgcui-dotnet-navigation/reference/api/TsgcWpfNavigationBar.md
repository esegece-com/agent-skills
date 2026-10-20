# TsgcWpfNavigationBar

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLNavigationBar, TsgcFMXNavigationBar (unit sgcNavigation_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfNavigationBar x:Name="WpfNavigationBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfNavigationBar` |
| `AllowMultiExpandProperty` | `bool` | `TsgcWpfNavigationBar` |
| `AnimateCollapseProperty` | `bool` | `TsgcWpfNavigationBar` |
| `CollapsedProperty` | `bool` | `TsgcWpfNavigationBar` |
| `CollapsedWidthProperty` | `int` | `TsgcWpfNavigationBar` |
| `ExpandedWidthProperty` | `int` | `TsgcWpfNavigationBar` |
| `FilterModeProperty` | `TsgcNavigationFilterMode` | `TsgcWpfNavigationBar` |
| `FilterProperty` | `string` | `TsgcWpfNavigationBar` |
| `GroupHeightProperty` | `int` | `TsgcWpfNavigationBar` |
| `IndentProperty` | `int` | `TsgcWpfNavigationBar` |
| `ItemHeightProperty` | `int` | `TsgcWpfNavigationBar` |
| `ModeProperty` | `TsgcNavigationMode` | `TsgcWpfNavigationBar` |
| `SearchPlaceholderProperty` | `string` | `TsgcWpfNavigationBar` |
| `SelectedIndexProperty` | `int` | `TsgcWpfNavigationBar` |
| `ShowMenuButtonProperty` | `bool` | `TsgcWpfNavigationBar` |
| `ShowSearchProperty` | `bool` | `TsgcWpfNavigationBar` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfNavigationBar` |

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
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` |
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
| `int ItemAtPos(double X, double Y, out TsgcNavigationPart aPart)` | `int` |
| `int ItemAtPos(double X, double Y)` | `int` |
| `Rect ItemRect(int aIndex)` | `Rect` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ScrollIntoView(int aIndex)` | `void` |
| `void UpdateCommands()` | `void` |

