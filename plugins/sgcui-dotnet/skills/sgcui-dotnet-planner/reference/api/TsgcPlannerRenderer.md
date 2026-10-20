# TsgcPlannerRenderer

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Rendering
host: none (model, shared by every host)
delphi: TsgcPlannerRenderer (unit sgcPlanner_Renderer)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerView ActiveView { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `DateTime Date { get; set; }` | `DateTime` |
| `string FontFile { get; set; }` | `string` |
| `string FontFileBold { get; set; }` | `string` |
| `TsgcPlannerRendererGanttOptions GanttOptions { get; set; }` | [TsgcPlannerRendererGanttOptions](../types/TsgcPlannerRendererGanttOptions.md) |
| `TsgcPlannerGanttView GanttView { get; }` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) |
| `int Height { get; set; }` | `int` |
| `TsgcPlannerRendererKanbanOptions KanbanOptions { get; set; }` | [TsgcPlannerRendererKanbanOptions](../types/TsgcPlannerRendererKanbanOptions.md) |
| `TsgcPlannerKanbanView KanbanView { get; }` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) |
| `double Scale { get; set; }` | `double` |
| `TsgcPlannerRendererSchedulerOptions SchedulerOptions { get; set; }` | [TsgcPlannerRendererSchedulerOptions](../types/TsgcPlannerRendererSchedulerOptions.md) |
| `TsgcPlannerSchedulerView SchedulerView { get; }` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPlannerRendererViewKind View { get; set; }` | [TsgcPlannerRendererViewKind](../types/TsgcPlannerRendererViewKind.md) |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int DeviceHeight()` | `int` |
| `int DeviceWidth()` | `int` |
| `void Dispose()` | `void` |
| `void RenderTo(TsgcUICanvas aCanvas)` | `void` |
| `void SaveToPNG(Stream aStream)` | `void` |
| `void SaveToPNG(string aFileName)` | `void` |
| `void SaveToSVG(Stream aStream)` | `void` |
| `void SaveToSVG(string aFileName)` | `void` |

