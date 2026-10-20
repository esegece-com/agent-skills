# TsgcWpfDashboard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Wpf
host: Wpf
delphi: TsgcVCLDashboard, TsgcFMXDashboard (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDashboard x:Name="WpfDashboard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ActiveBreakpointProperty` | `TsgcDashboardBreakpoint` | `TsgcWpfDashboard` |
| `AllowDragProperty` | `bool` | `TsgcWpfDashboard` |
| `AllowResizeProperty` | `bool` | `TsgcWpfDashboard` |
| `AutoFlowProperty` | `bool` | `TsgcWpfDashboard` |
| `ColumnsProperty` | `int` | `TsgcWpfDashboard` |
| `EditModeProperty` | `bool` | `TsgcWpfDashboard` |
| `GapProperty` | `int` | `TsgcWpfDashboard` |
| `PaddingProperty` | `int` | `TsgcWpfDashboard` |
| `RowHeightProperty` | `int` | `TsgcWpfDashboard` |
| `ShowFilterBarProperty` | `bool` | `TsgcWpfDashboard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfDashboard` |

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
| `Dictionary<string, TsgcDashboardDataSource> DataSources { get; }` | `Dictionary<string, TsgcDashboardDataSource>` |
| `bool EditMode { get; set; }` | `bool` |
| `TsgcWpfDashboardFilterBar FilterBar { get; }` | `TsgcWpfDashboardFilterBar` |
| `bool FocusRingVisible { get; }` | `bool` |
| `int Gap { get; set; }` | `int` |
| `TsgcWpfDashboardTile KeyboardTile { get; }` | `TsgcWpfDashboardTile` |
| `TsgcDashboardLayout Layout { get; }` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) |
| `TsgcUINotifyEvent OnLayoutChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `int Padding { get; set; }` | `int` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `int RowHeight { get; set; }` | `int` |
| `TsgcWpfDashboardTile SelectedTile { get; set; }` | `TsgcWpfDashboardTile` |
| `bool ShowFilterBar { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `Collection<TsgcWpfDashboardTile> Tiles { get; }` | `Collection<TsgcWpfDashboardTile>` |

## Events

| Event | Handler |
| --- | --- |
| `BreakpointChanged` | `EventHandler` |
| `FilterChanged` | `EventHandler<TsgcWpfDashboardFilterEventArgs>` |
| `SelectionChanged` | `EventHandler` |
| `TileAdded` | `EventHandler<TsgcWpfDashboardTileEventArgs>` |
| `TileRemoving` | `EventHandler<TsgcWpfDashboardTileRemovingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWpfDashboardTile AddTile(string aKind)` | `TsgcWpfDashboardTile` |
| `void ApplyTheme()` | `void` |
| `void Arrange()` | `void` |
| `void ClearFilters()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool IsRuntimeTile(TsgcWpfDashboardTile aTile)` | `bool` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `void NotifyDesignChange()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool Redo()` | `bool` |
| `bool RemoveTile(TsgcWpfDashboardTile aTile)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool Undo()` | `bool` |

