# TsgcWinFormsNavigationBar

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLNavigationBar, TsgcFMXNavigationBar (unit sgcNavigation_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowMultiExpand { get; set; }` | `bool` |
| `bool AnimateCollapse { get; set; }` | `bool` |
| `bool Collapsed { get; set; }` | `bool` |
| `int CollapsedWidth { get; set; }` | `int` |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `int ExpandedWidth { get; set; }` | `int` |
| `string Filter { get; set; }` | `string` |
| `TsgcNavigationFilterMode FilterMode { get; set; }` | [TsgcNavigationFilterMode](../types/TsgcNavigationFilterMode.md) |
| `uint FrameCount { get; }` | `uint` |
| `int GroupHeight { get; set; }` | `int` |
| `ImageList Images { get; set; }` | `ImageList` |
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
| `int ItemAtPos(int X, int Y, out TsgcNavigationPart aPart)` | `int` |
| `int ItemAtPos(int X, int Y)` | `int` |
| `Rectangle ItemRect(int aIndex)` | `Rectangle` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ScrollIntoView(int aIndex)` | `void` |
| `void UpdateCommands()` | `void` |

