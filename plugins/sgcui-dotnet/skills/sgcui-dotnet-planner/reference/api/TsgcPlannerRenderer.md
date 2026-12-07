# TsgcPlannerRenderer

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Rendering
host: none (model, shared by every host)
delphi: TsgcPlannerRenderer (unit sgcPlanner_Renderer)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Renderer

**TsgcPlannerRenderer** paints a Scheduler, Gantt or Kanban view of a TsgcPlannerData without a window, to any TsgcUICanvas, to a PNG or to an SVG, so a server, a report or a console application gives the same picture a form shows. It owns one view model of each kind, the same classes the controls create, so the output matches the controls pixel for pixel. It is framework neutral and runs on Windows and Linux64, in every edition.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPlannerView ActiveView { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) | Public, read only. The view model of View. |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | As on the controls. |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data to paint. The selection is SelectedId of the data. |
| `DateTime Date { get; set; }` | `DateTime` | The date of the Scheduler. 0 (default) follows the clock. |
| `string FontFile { get; set; }` | `string` | TrueType files to measure and draw the text with. Empty (default) uses the embedded font. The Kanban wraps the card titles with FontFile. |
| `string FontFileBold { get; set; }` | `string` | TrueType files to measure and draw the text with. Empty (default) uses the embedded font. The Kanban wraps the card titles with FontFile. |
| `TsgcPlannerRendererGanttOptions GanttOptions { get; set; }` | [TsgcPlannerRendererGanttOptions](../types/TsgcPlannerRendererGanttOptions.md) | Columns, TreeWidth, RowHeight, TimeScale, DurationUnit, BarColorMode, ShowProgress, ShowToday, ShowDependencies, ShowCriticalPath and ShowBaseline, as on TsgcVCLGantt. |
| `TsgcPlannerGanttView GanttView { get; }` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `int Height { get; set; }` | `int` | The size in DIPs. Default 800 x 600. |
| `TsgcPlannerRendererKanbanOptions KanbanOptions { get; set; }` | [TsgcPlannerRendererKanbanOptions](../types/TsgcPlannerRendererKanbanOptions.md) | ColumnSource, Columns, ShowUnknownColumn, SwimlaneBy, WIPMode and CardOptions, as on TsgcVCLKanban. |
| `TsgcPlannerKanbanView KanbanView { get; }` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `double Scale { get; set; }` | `double` | The HiDPI factor. The output is Round(Width * Scale) x Round(Height * Scale) pixels. Default 1. |
| `TsgcPlannerRendererSchedulerOptions SchedulerOptions { get; set; }` | [TsgcPlannerRendererSchedulerOptions](../types/TsgcPlannerRendererSchedulerOptions.md) | View, Options and TimeScale of the Scheduler, as on TsgcVCLScheduler. |
| `TsgcPlannerSchedulerView SchedulerView { get; }` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | As on the controls. |
| `TsgcPlannerRendererViewKind View { get; set; }` | [TsgcPlannerRendererViewKind](../types/TsgcPlannerRendererViewKind.md) | prvScheduler (default), prvGantt or prvKanban. |
| `int Width { get; set; }` | `int` | The size in DIPs. Default 800 x 600. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int DeviceHeight()` | `int` | The size of the output in pixels. |
| `int DeviceWidth()` | `int` | The size of the output in pixels. |
| `void Dispose()` | `void` | |
| `void RenderTo(TsgcUICanvas aCanvas)` | `void` | Paints the view on a TsgcUICanvas of DeviceWidth x DeviceHeight pixels. |
| `void SaveToPNG(Stream aStream)` | `void` | The view as a PNG. |
| `void SaveToPNG(string aFileName)` | `void` | The view as a PNG. |
| `void SaveToSVG(Stream aStream)` | `void` | The view as an SVG. |
| `void SaveToSVG(string aFileName)` | `void` | The view as an SVG. |

