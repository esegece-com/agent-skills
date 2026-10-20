# TsgcAvaloniaDashboard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboard, TsgcFMXDashboard (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboard x:Name="AvaloniaDashboard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ActiveBreakpointProperty` | `TsgcDashboardBreakpoint` | `TsgcAvaloniaDashboard` |
| `AllowDragProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `AllowResizeProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `AutoFlowProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `ColumnsProperty` | `int` | `TsgcAvaloniaDashboard` |
| `EditModeProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `GapProperty` | `int` | `TsgcAvaloniaDashboard` |
| `PaddingProperty` | `int` | `TsgcAvaloniaDashboard` |
| `RowHeightProperty` | `int` | `TsgcAvaloniaDashboard` |
| `ShowFilterBarProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaDashboard` |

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
| `TsgcAvaloniaDashboardFilterBar FilterBar { get; }` | `TsgcAvaloniaDashboardFilterBar` |
| `bool FocusRingVisible { get; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int Gap { get; set; }` | `int` |
| `TsgcAvaloniaDashboardTile KeyboardTile { get; }` | `TsgcAvaloniaDashboardTile` |
| `TsgcDashboardLayout Layout { get; }` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcUINotifyEvent OnLayoutChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `int Padding { get; set; }` | `int` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `int RowHeight { get; set; }` | `int` |
| `TsgcAvaloniaDashboardTile SelectedTile { get; set; }` | `TsgcAvaloniaDashboardTile` |
| `bool ShowFilterBar { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `AvaloniaList<TsgcAvaloniaDashboardTile> Tiles { get; }` | `AvaloniaList<TsgcAvaloniaDashboardTile>` |
| `double VerticalOffset { get; set; }` | `double` |

## Events

| Event | Handler |
| --- | --- |
| `BreakpointChanged` | `EventHandler` |
| `FilterChanged` | `EventHandler<TsgcAvaloniaDashboardFilterEventArgs>` |
| `SelectionChanged` | `EventHandler` |
| `TileAdded` | `EventHandler<TsgcAvaloniaDashboardTileEventArgs>` |
| `TileRemoving` | `EventHandler<TsgcAvaloniaDashboardTileRemovingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaDashboardTile AddTile(string aKind)` | `TsgcAvaloniaDashboardTile` |
| `void ApplyTheme()` | `void` |
| `void Arrange()` | `void` |
| `void ClearFilters()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `string DataSourceName(TsgcDashboardDataSource aSource)` | `string` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `bool IsRuntimeTile(TsgcAvaloniaDashboardTile aTile)` | `bool` |
| `void LoadLayout(string aJSON)` | `void` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromStream(Stream aStream)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void NotifyDesignChange()` | `void` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool Redo()` | `bool` |
| `bool RemoveTile(TsgcAvaloniaDashboardTile aTile)` | `bool` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool Undo()` | `bool` |

