# TsgcWinFormsDashboard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.WinForms
host: WinForms
delphi: TsgcVCLDashboard, TsgcFMXDashboard (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcDashboardBreakpoint ActiveBreakpoint { get; }` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) |
| `bool AllowDrag { get; set; }` | `bool` |
| `bool AllowResize { get; set; }` | `bool` |
| `bool AutoFlow { get; set; }` | `bool` |
| `TsgcDashboardBreakpoints Breakpoints { get; set; }` | [TsgcDashboardBreakpoints](../types/TsgcDashboardBreakpoints.md) |
| `bool CanRedo { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `int Columns { get; set; }` | `int` |
| `bool EditMode { get; set; }` | `bool` |
| `TsgcWinFormsDashboardFilterBar FilterBar { get; }` | `TsgcWinFormsDashboardFilterBar` |
| `bool FocusRingVisible { get; }` | `bool` |
| `int Gap { get; set; }` | `int` |
| `TsgcWinFormsDashboardTile KeyboardTile { get; }` | `TsgcWinFormsDashboardTile` |
| `TsgcDashboardLayout Layout { get; }` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) |
| `TsgcUINotifyEvent OnBreakpointChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcWinFormsDashboardFilterEvent OnFilterChanged { get; set; }` | [TsgcWinFormsDashboardFilterEvent](../types/TsgcWinFormsDashboardFilterEvent.md) |
| `TsgcUINotifyEvent OnLayoutChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnSelectionChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcWinFormsDashboardTileEvent OnTileAdded { get; set; }` | [TsgcWinFormsDashboardTileEvent](../types/TsgcWinFormsDashboardTileEvent.md) |
| `TsgcWinFormsDashboardTileRemovingEvent OnTileRemoving { get; set; }` | [TsgcWinFormsDashboardTileRemovingEvent](../types/TsgcWinFormsDashboardTileRemovingEvent.md) |
| `int Padding { get; set; }` | `int` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `int RowHeight { get; set; }` | `int` |
| `TsgcWinFormsDashboardTile SelectedTile { get; set; }` | `TsgcWinFormsDashboardTile` |
| `bool ShowFilterBar { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsDashboardTile AddTile(string aKind)` | `TsgcWinFormsDashboardTile` |
| `void ApplyTheme()` | `void` |
| `void Arrange()` | `void` |
| `void ClearFilters()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `void NotifyDesignChange()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool Redo()` | `bool` |
| `bool RemoveTile(TsgcWinFormsDashboardTile aTile)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool Undo()` | `bool` |

