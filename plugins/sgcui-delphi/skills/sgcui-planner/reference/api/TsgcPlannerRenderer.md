# TsgcPlannerRenderer

unit: sgcPlanner_Renderer

Add `sgcPlanner_Renderer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ActiveView: TsgcPlannerView (read-only)` | [TsgcPlannerView](../types/TsgcPlannerView.md) | `__property TsgcPlannerView * ActiveView /* read-only */;` |
| `SchedulerView: TsgcPlannerSchedulerView (read-only)` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | `__property TsgcPlannerSchedulerView * SchedulerView /* read-only */;` |
| `GanttView: TsgcPlannerGanttView (read-only)` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) | `__property TsgcPlannerGanttView * GanttView /* read-only */;` |
| `KanbanView: TsgcPlannerKanbanView (read-only)` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | `__property TsgcPlannerKanbanView * KanbanView /* read-only */;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `View: TsgcPlannerRendererViewKind` | [TsgcPlannerRendererViewKind](../types/TsgcPlannerRendererViewKind.md) | `__property TsgcPlannerRendererViewKind View;` |
| `Date: TDateTime` | `TDateTime` | `__property System::TDateTime Date;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `Scale: Double` | `Double` | `__property double Scale;` |
| `FontFile: string` | `string` | `__property UnicodeString FontFile;` |
| `FontFileBold: string` | `string` | `__property UnicodeString FontFileBold;` |
| `SchedulerOptions: TsgcPlannerRendererSchedulerOptions` | [TsgcPlannerRendererSchedulerOptions](../types/TsgcPlannerRendererSchedulerOptions.md) | `__property TsgcPlannerRendererSchedulerOptions * SchedulerOptions;` |
| `GanttOptions: TsgcPlannerRendererGanttOptions` | [TsgcPlannerRendererGanttOptions](../types/TsgcPlannerRendererGanttOptions.md) | `__property TsgcPlannerRendererGanttOptions * GanttOptions;` |
| `KanbanOptions: TsgcPlannerRendererKanbanOptions` | [TsgcPlannerRendererKanbanOptions](../types/TsgcPlannerRendererKanbanOptions.md) | `__property TsgcPlannerRendererKanbanOptions * KanbanOptions;` |

## Methods

Delphi

```pascal
function DeviceWidth: Integer;
function DeviceHeight: Integer;
procedure RenderTo(aCanvas: TsgcUICanvas);
procedure SaveToPNG(aStream: TStream);
procedure SaveToSVG(aStream: TStream);
```

C++Builder

```cpp
int __fastcall DeviceWidth();
int __fastcall DeviceHeight();
void __fastcall RenderTo(TsgcUICanvas * aCanvas);
void __fastcall SaveToPNG(TStream * aStream);
void __fastcall SaveToSVG(TStream * aStream);
```

