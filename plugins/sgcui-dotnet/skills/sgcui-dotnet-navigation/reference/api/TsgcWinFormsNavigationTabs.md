# TsgcWinFormsNavigationTabs

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLNavigationTabs, TsgcFMXNavigationTabs (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveIndex { get; set; }` | `int` |
| `TsgcNavigationTabCloseButtons CloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) |
| `TsgcNavigationTabsController Controller { get; }` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `uint FrameCount { get; }` | `uint` |
| `bool HandleCloseShortcuts { get; set; }` | `bool` |
| `ImageList Images { get; set; }` | `ImageList` |
| `ContextMenuStrip ListMenu { get; }` | `ContextMenuStrip` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcNavigationTabsModel Model { get; }` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) |
| `TsgcUINotifyEvent OnNewTab { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcNavigationTabCloseEvent OnTabClose { get; set; }` | [TsgcNavigationTabCloseEvent](../types/TsgcNavigationTabCloseEvent.md) |
| `TsgcNavigationTabMovedEvent OnTabMoved { get; set; }` | [TsgcNavigationTabMovedEvent](../types/TsgcNavigationTabMovedEvent.md) |
| `TsgcWinFormsNavigationTabTearOffEvent OnTabTearOff { get; set; }` | [TsgcWinFormsNavigationTabTearOffEvent](../types/TsgcWinFormsNavigationTabTearOffEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowListButton { get; set; }` | `bool` |
| `bool ShowNewButton { get; set; }` | `bool` |
| `int TabMaxWidth { get; set; }` | `int` |
| `int TabMinWidth { get; set; }` | `int` |
| `TsgcNavigationTabSizing TabSizing { get; set; }` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) |
| `TsgcNavigationTabs Tabs { get; }` | [TsgcNavigationTabs](../types/TsgcNavigationTabs.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |

