# TsgcPlannerRenderer - Example

Extracted from `ReportMain.pas` in the **Planner/Delphi/HeadlessReport** demo: the interface `uses` clause, the `TsgcPlannerRenderer` instance declarations and the routines that use them.

API reference: [TsgcPlannerRenderer](../reference/api/TsgcPlannerRenderer.md)
Source demo: `Planner/Delphi/HeadlessReport` (file `ReportMain.pas`)

```pascal
uses
  Classes, SysUtils,
  // sgc
  sgcUICore_Theme, sgcPlanner_DateUtils, sgcPlanner_Data, sgcPlanner_TimeScale,
  sgcPlanner_Scheduler, sgcPlanner_Gantt, sgcPlanner_Kanban,
  sgcPlanner_Renderer, sgcPlanner_JSON;

  oRenderer: TsgcPlannerRenderer;
  oRenderer: TsgcPlannerRenderer;
  oRenderer: TsgcPlannerRenderer;

procedure SetupRenderer(aRenderer: TsgcPlannerRenderer;
  aKind: TsgcPlannerRendererViewKind);
begin
  aRenderer.View := aKind;
  aRenderer.Width := CS_REPORT_WIDTH;
  aRenderer.Height := CS_REPORT_HEIGHT;
  case aKind of
    prvScheduler:
      begin
        // the work week of the project start, from 8:00
        aRenderer.Date := DoBaseDate;
        aRenderer.SchedulerOptions.View := psvWorkWeek;
        aRenderer.SchedulerView.ScrollToTime(DoAt(0, 8, 0));
      end;
    prvGantt:
      begin
        // the whole plan: every row expanded, zoomed to fit the width
        aRenderer.GanttOptions.TreeWidth := 300;
        aRenderer.GanttView.ExpandAll;
        aRenderer.GanttView.ZoomToFit;
      end;
    prvKanban:
      aRenderer.KanbanOptions.SwimlaneBy := pslResource;
  end;
end;

function WriteReports(aData: TsgcPlannerData; const aOutDir: string): Integer;
var
  oRenderer: TsgcPlannerRenderer;
  vKind: TsgcPlannerRendererViewKind;
begin
  Result := 0;
  ForceDirectories(aOutDir);
  for vKind := Low(TsgcPlannerRendererViewKind) to
    High(TsgcPlannerRendererViewKind) do
  begin
    oRenderer := TsgcPlannerRenderer.Create(nil);
    try
      oRenderer.Data := aData;
      SetupRenderer(oRenderer, vKind);
      oRenderer.SaveToPNG(aOutDir + CS_VIEW_NAMES[vKind] + '.png');
      oRenderer.SaveToSVG(aOutDir + CS_VIEW_NAMES[vKind] + '.svg');
      Inc(Result, 2);
    finally
      oRenderer.Free;
    end;
  end;
end;

function DoRenderBytes(aData: TsgcPlannerData;
  aKind: TsgcPlannerRendererViewKind; aTheme: TsgcUITheme;
  aScale: Double): TBytes;
var
  oRenderer: TsgcPlannerRenderer;
  oStream: TMemoryStream;
begin
  oRenderer := TsgcPlannerRenderer.Create(nil);
  oStream := TMemoryStream.Create;
  try
    oRenderer.Data := aData;
    SetupRenderer(oRenderer, aKind);
    oRenderer.Theme := aTheme;
    oRenderer.Scale := aScale;
    oRenderer.SaveToPNG(oStream);
    SetLength(Result, oStream.Size);
    if oStream.Size > 0 then
      Move(oStream.Memory^, Result[0], oStream.Size);
  finally
    oStream.Free;
    oRenderer.Free;
  end;
end;

function RunSnapshot(const aFileName: string): Integer;
var
  oData: TsgcPlannerData;
  oRenderer: TsgcPlannerRenderer;
begin
  // the Gantt page of the report, for the build verification
  oData := TsgcPlannerData.Create(nil);
  oRenderer := TsgcPlannerRenderer.Create(nil);
  try
    CreateSampleProject(oData);
    oRenderer.Data := oData;
    SetupRenderer(oRenderer, prvGantt);
    oRenderer.SaveToPNG(aFileName);
    Result := 0;
  finally
    oRenderer.Free;
    oData.Free;
  end;
end;

```

