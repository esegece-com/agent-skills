# TsgcPlannerRenderer

unit: sgcPlanner_Renderer

Add `sgcPlanner_Renderer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Renderer

**TsgcPlannerRenderer** paints a Scheduler, Gantt or Kanban view of a TsgcPlannerData without a window, to any TsgcUICanvas, to a PNG or to an SVG, so a server, a report or a console application gives the same picture a form shows. It owns one view model of each kind, the same classes the controls create, so the output matches the controls pixel for pixel. It is framework neutral and runs on Windows and Linux64, in every edition.

**Events**

TsgcPlannerRenderer has no events. The OnItemChanging and OnChange events of the data are raised as usual when the data changes.

### Example: A Gantt as SVG and a dark month as a HiDPI PNG

```pascal
uses
  SysUtils, Classes,
  sgcUICore_Theme, sgcPlanner_Data, sgcPlanner_Scheduler, sgcPlanner_Renderer;

procedure ExportViews(aData: TsgcPlannerData; const aFolder: string);
var
  oRenderer: TsgcPlannerRenderer;
begin
  oRenderer := TsgcPlannerRenderer.Create(nil);
  try
    oRenderer.Data := aData;
    oRenderer.Width := 1200;
    oRenderer.Height := 700;
    // the Gantt with every summary open, as SVG
    oRenderer.View := prvGantt;
    oRenderer.GanttOptions.ShowCriticalPath := True;
    oRenderer.GanttView.ExpandAll;
    oRenderer.SaveToSVG(IncludeTrailingPathDelimiter(aFolder) + 'gantt.svg');
    // the month of October in the dark theme, as a HiDPI PNG
    oRenderer.View := prvScheduler;
    oRenderer.Theme := utDark;
    oRenderer.Scale := 2;
    oRenderer.Date := EncodeDate(2026, 10, 1);
    oRenderer.SchedulerOptions.View := psvMonth;
    oRenderer.SaveToPNG(IncludeTrailingPathDelimiter(aFolder) + 'month.png');
  finally
    oRenderer.Free;
  end;
end;
```

C++Builder: In C++Builder, the image of a Gantt control on a form:

```cpp
#include <vcl.h>
#include "sgcPlanner_Data.hpp"
#include "sgcPlanner_Gantt_VCL.hpp"
#include "sgcPlanner_Renderer.hpp"

void __fastcall ExportGantt(TsgcVCLGantt *Gantt, const String &FileName)
{
  TsgcPlannerRenderer *Renderer = new TsgcPlannerRenderer(NULL);
  try
  {
    // the same data, options and size as the control on the form
    Renderer->Data = Gantt->Data;
    Renderer->View = prvGantt;
    Renderer->Width = Gantt->ClientWidth;
    Renderer->Height = Gantt->ClientHeight;
    Renderer->GanttOptions->Assign(Gantt->GanttView);
    Renderer->SaveToPNG(FileName);
  }
  __finally
  {
    delete Renderer;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ActiveView: TsgcPlannerView (read-only)` | [TsgcPlannerView](../types/TsgcPlannerView.md) | `__property TsgcPlannerView * ActiveView /* read-only */;` | Public, read only. The view model of View. |
| `SchedulerView: TsgcPlannerSchedulerView (read-only)` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | `__property TsgcPlannerSchedulerView * SchedulerView /* read-only */;` | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `GanttView: TsgcPlannerGanttView (read-only)` | [TsgcPlannerGanttView](../types/TsgcPlannerGanttView.md) | `__property TsgcPlannerGanttView * GanttView /* read-only */;` | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `KanbanView: TsgcPlannerKanbanView (read-only)` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | `__property TsgcPlannerKanbanView * KanbanView /* read-only */;` | Public, read only. The view models, for what the options do not cover, such as ExpandAll, Collapse or ScrollToTime. Their size follows Width and Height, so a scroll set before the render is kept. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data to paint. The selection is SelectedId of the data. |
| `View: TsgcPlannerRendererViewKind` | [TsgcPlannerRendererViewKind](../types/TsgcPlannerRendererViewKind.md) | `__property TsgcPlannerRendererViewKind View;` | prvScheduler (default), prvGantt or prvKanban. |
| `Date: TDateTime` | `TDateTime` | `__property System::TDateTime Date;` | The date of the Scheduler. 0 (default) follows the clock. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | As on the controls. |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` | As on the controls. |
| `Width: Integer` | `Integer` | `__property int Width;` | The size in DIPs. Default 800 x 600. |
| `Height: Integer` | `Integer` | `__property int Height;` | The size in DIPs. Default 800 x 600. |
| `Scale: Double` | `Double` | `__property double Scale;` | The HiDPI factor. The output is Round(Width * Scale) x Round(Height * Scale) pixels. Default 1. |
| `FontFile: string` | `string` | `__property UnicodeString FontFile;` | TrueType files to measure and draw the text with. Empty (default) uses the embedded font. The Kanban wraps the card titles with FontFile. |
| `FontFileBold: string` | `string` | `__property UnicodeString FontFileBold;` | TrueType files to measure and draw the text with. Empty (default) uses the embedded font. The Kanban wraps the card titles with FontFile. |
| `SchedulerOptions: TsgcPlannerRendererSchedulerOptions` | [TsgcPlannerRendererSchedulerOptions](../types/TsgcPlannerRendererSchedulerOptions.md) | `__property TsgcPlannerRendererSchedulerOptions * SchedulerOptions;` | View, Options and TimeScale of the Scheduler, as on TsgcVCLScheduler. |
| `GanttOptions: TsgcPlannerRendererGanttOptions` | [TsgcPlannerRendererGanttOptions](../types/TsgcPlannerRendererGanttOptions.md) | `__property TsgcPlannerRendererGanttOptions * GanttOptions;` | Columns, TreeWidth, RowHeight, TimeScale, DurationUnit, BarColorMode, ShowProgress, ShowToday, ShowDependencies, ShowCriticalPath and ShowBaseline, as on TsgcVCLGantt. |
| `KanbanOptions: TsgcPlannerRendererKanbanOptions` | [TsgcPlannerRendererKanbanOptions](../types/TsgcPlannerRendererKanbanOptions.md) | `__property TsgcPlannerRendererKanbanOptions * KanbanOptions;` | ColumnSource, Columns, ShowUnknownColumn, SwimlaneBy, WIPMode and CardOptions, as on TsgcVCLKanban. |

## Methods

Delphi

```pascal
function DeviceWidth: Integer;
function DeviceHeight: Integer;
procedure RenderTo(aCanvas: TsgcUICanvas);
procedure SaveToPNG(aStream: TStream);
procedure SaveToPNG(const aFileName: string);
procedure SaveToSVG(aStream: TStream);
procedure SaveToSVG(const aFileName: string);
```

C++Builder

```cpp
int __fastcall DeviceWidth();
int __fastcall DeviceHeight();
void __fastcall RenderTo(TsgcUICanvas * aCanvas);
void __fastcall SaveToPNG(TStream * aStream);
void __fastcall SaveToPNG(const UnicodeString aFileName);
void __fastcall SaveToSVG(TStream * aStream);
void __fastcall SaveToSVG(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `DeviceWidth` | The size of the output in pixels. |
| `DeviceHeight` | The size of the output in pixels. |
| `RenderTo` | Paints the view on a TsgcUICanvas of DeviceWidth x DeviceHeight pixels. |
| `SaveToPNG` | The view as a PNG. |
| `SaveToSVG` | The view as an SVG. |

## Method details

### DeviceWidth

The size of the output in pixels.

```pascal
function DeviceWidth: Integer;
```

```cpp
int __fastcall DeviceWidth();
```

**Returns:** Integer

### DeviceHeight

The size of the output in pixels.

```pascal
function DeviceHeight: Integer;
```

```cpp
int __fastcall DeviceHeight();
```

**Returns:** Integer

### RenderTo

Paints the view on a TsgcUICanvas of DeviceWidth x DeviceHeight pixels.

```pascal
procedure RenderTo(aCanvas: TsgcUICanvas);
```

```cpp
void __fastcall RenderTo(TsgcUICanvas * aCanvas);
```

### SaveToPNG

The view as a PNG.

```pascal
procedure SaveToPNG(aStream: TStream);
procedure SaveToPNG(const aFileName: string);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream);
void __fastcall SaveToPNG(const UnicodeString aFileName);
```

### SaveToSVG

The view as an SVG.

```pascal
procedure SaveToSVG(aStream: TStream);
procedure SaveToSVG(const aFileName: string);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream);
void __fastcall SaveToSVG(const UnicodeString aFileName);
```

