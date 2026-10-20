# TsgcWinFormsNavigationBreadcrumb

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLNavigationBreadcrumb, TsgcFMXNavigationBreadcrumb (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AutoTruncate { get; set; }` | `bool` |
| `TsgcNavigationBreadcrumbController Controller { get; }` | [TsgcNavigationBreadcrumbController](../types/TsgcNavigationBreadcrumbController.md) |
| `DockStyle Dock { get; set; }` | `DockStyle` |
| `bool EditReadOnly { get; set; }` | `bool` |
| `TsgcWinFormsNavigationBreadcrumbEdit Editor { get; }` | `TsgcWinFormsNavigationBreadcrumbEdit` |
| `uint FrameCount { get; }` | `uint` |
| `ImageList Images { get; set; }` | `ImageList` |
| `ContextMenuStrip ListMenu { get; }` | `ContextMenuStrip` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcNavigationBreadcrumbModel Model { get; }` | [TsgcNavigationBreadcrumbModel](../types/TsgcNavigationBreadcrumbModel.md) |
| `TsgcWinFormsNavigationBar NavigationBar { get; set; }` | `TsgcWinFormsNavigationBar` |
| `TsgcNavigationBreadcrumbChildrenEvent OnGetChildren { get; set; }` | [TsgcNavigationBreadcrumbChildrenEvent](../types/TsgcNavigationBreadcrumbChildrenEvent.md) |
| `TsgcNavigationBreadcrumbListItemEvent OnListItemClick { get; set; }` | [TsgcNavigationBreadcrumbListItemEvent](../types/TsgcNavigationBreadcrumbListItemEvent.md) |
| `TsgcNavigationBreadcrumbPathEditEvent OnPathEdit { get; set; }` | [TsgcNavigationBreadcrumbPathEditEvent](../types/TsgcNavigationBreadcrumbPathEditEvent.md) |
| `TsgcNavigationBreadcrumbSegmentEvent OnSegmentClick { get; set; }` | [TsgcNavigationBreadcrumbSegmentEvent](../types/TsgcNavigationBreadcrumbSegmentEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `string Path { get; set; }` | `string` |
| `string PathDelimiter { get; set; }` | `string` |
| `TsgcNavigationBreadcrumbSegments Segments { get; }` | [TsgcNavigationBreadcrumbSegments](../types/TsgcNavigationBreadcrumbSegments.md) |
| `bool ShowRootIcon { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |

