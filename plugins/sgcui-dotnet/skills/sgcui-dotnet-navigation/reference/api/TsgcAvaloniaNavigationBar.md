# TsgcAvaloniaNavigationBar

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationBar, TsgcFMXNavigationBar (unit sgcNavigation_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_VCL

**TsgcVCLNavigationBar** is the VCL navigation bar, Windows only. It is aligned to the left by default and shows its Items as rows, in sidebar mode or in accordion mode. It handles the mouse, the wheel, the keyboard and the hints, and it scrolls when the rows are taller than the control. All sizes are logical pixels multiplied by PPI / 96.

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

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | Colour of the selection, the focus and the badges as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `bool AllowMultiExpand { get; set; }` | `bool` | In accordion mode, lets more than one group be expanded. When False (default), expanding a group collapses the others. |
| `bool AnimateCollapse { get; set; }` | `bool` | Animates the width over about 150 ms when Collapsed changes at run time. Default True. |
| `bool Collapsed { get; set; }` | `bool` | Shows the bar as an icon rail CollapsedWidth wide instead of ExpandedWidth. Default False. |
| `int CollapsedWidth { get; set; }` | `int` | Width of the icon rail in logical pixels. Default 56. |
| `int ExpandedWidth { get; set; }` | `int` | Width of the expanded bar in logical pixels. Default 220. |
| `string Filter { get; set; }` | `string` | |
| `TsgcNavigationFilterMode FilterMode { get; set; }` | [TsgcNavigationFilterMode](../types/TsgcNavigationFilterMode.md) | |
| `uint FrameCount { get; }` | `uint` | |
| `int GroupHeight { get; set; }` | `int` | Height of a group header row in logical pixels. Default 32. A group header shows its ImageIndex image in the same column as the items, in the sidebar, accordion and tree modes. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the item ImageIndex. The images are drawn at their own size. |
| `int Indent { get; set; }` | `int` | Indent of the items of a group in accordion mode, in logical pixels. Default 16. |
| `int ItemHeight { get; set; }` | `int` | Height of an item row in logical pixels. Default 40. |
| `TsgcNavigationItems Items { get; }` | [TsgcNavigationItems](../types/TsgcNavigationItems.md) | The items and group headers, in display order. See TsgcNavigationItems. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcNavigationMode Mode { get; set; }` | [TsgcNavigationMode](../types/TsgcNavigationMode.md) | nbmSidebar (default), a flat list, or nbmAccordion, groups that expand and collapse. |
| `TsgcNavigationModel Model { get; }` | [TsgcNavigationModel](../types/TsgcNavigationModel.md) | The model of the bar. See TsgcNavigationModel. |
| `TsgcUINotifyEvent OnCollapsedChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Collapsed changed. |
| `TsgcNavigationItemEvent OnItemClick { get; set; }` | [TsgcNavigationItemEvent](../types/TsgcNavigationItemEvent.md) | An enabled item was clicked, tapped or activated with Enter or Space. The item is already selected. The item OnClick or its Action runs after this event. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | SelectedIndex changed, by the user or from code. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int ScrollY { get; }` | `int` | The vertical scroll offset in device pixels. |
| `string SearchPlaceholder { get; set; }` | `string` | |
| `int SelectedIndex { get; set; }` | `int` | Index of the selected item, -1 (default) when none. An index out of range becomes -1. |
| `bool ShowMenuButton { get; set; }` | `bool` | Shows a menu button row at the top of the bar, above the search row and also in the collapsed rail. A click, Enter or Space toggles Collapsed. Default False. See Footer and Menu Button. |
| `bool ShowSearch { get; set; }` | `bool` | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `int CommandCount()` | `int` | |
| `void ContentChanged()` | `void` | |
| `bool ExecuteCommand(int aIndex)` | `bool` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` | |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` | |
| `bool HitTest(Point point)` | `bool` | |
| `int ItemAtPos(double X, double Y, out TsgcNavigationPart aPart)` | `int` | The item at a point of the control, -1 when none. An overload also returns the part under the point, npItem or npExpander. |
| `int ItemAtPos(double X, double Y)` | `int` | The item at a point of the control, -1 when none. An overload also returns the part under the point, npItem or npExpander. |
| `Rect ItemRect(int aIndex)` | `Rect` | The row of an item in control coordinates, scrolled, or an empty rectangle when the item is not shown. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void ScrollIntoView(int aIndex)` | `void` | Scrolls the bar so the row of the item is visible. |
| `void UpdateCommands()` | `void` | |

