# TsgcFMXScheduler - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/PlannerFMX** demo: the interface `uses` clause, the `TsgcFMXScheduler` instance declarations and the routines that use them.

API reference: [TsgcFMXScheduler](../reference/api/TsgcFMXScheduler.md)
Source demo: `Planner/Delphi/PlannerFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Rtti,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Controls.Presentation,
  FMX.Platform,
  // sgc
  sgcUICore_Theme, sgcUICore_AI, sgcPlanner_SmartPaste, sgcPlanner_FMX,
  sgcPlanner_Data, sgcPlanner_View, sgcPlanner_TimeScale,
  sgcPlanner_Scheduler, sgcPlanner_Gantt, sgcPlanner_Kanban,
  sgcPlanner_Renderer, sgcPlanner_Scheduler_FMX, sgcPlanner_Gantt_FMX,
  sgcPlanner_Kanban_FMX;

    Scheduler: TsgcFMXScheduler;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  cbView.Items.Add('Day');
  cbView.Items.Add('Work week');
  cbView.Items.Add('Week');
  cbView.Items.Add('Month');
  cbView.Items.Add('Agenda');
  cbView.Items.Add('Timeline');
  DoCreateProject;
  PlannerData.OnChange := DoDataChange;
  cbView.ItemIndex := Ord(psvWorkWeek);
  Scheduler.Date := DoBaseDate;
  Scheduler.ScrollToTime(DoAt(0, 8, 0));
  Gantt.ExpandAll;
  Gantt.ScrollToTime(DoBaseDate - 1);
  Kanban.SwimlaneBy := pslResource;
  DoShowInfo;
  // hidden switches used by the build verification:
  // /snapshot <file.png> saves the window to a PNG file and exits;
  // /test [file.txt] (also -test and --test) drives the three views, writes
  // one PASS / FAIL line per check to the file and exits with the failure
  // count
  if DoFindSwitch('snapshot', vArg) and (vArg <> '') then
  begin
    FSnapshotFile := vArg;
    tmrSnapshot.Enabled := True;
  end
  else if DoFindSwitch('test', vArg) then
  begin
    if vArg <> '' then
      FTestFile := vArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'plannerfmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.cbViewChange(Sender: TObject);
begin
  if cbView.ItemIndex >= 0 then
    Scheduler.View := TsgcPlannerSchedulerViewKind(cbView.ItemIndex);
end;

procedure TFormMain.chkDarkChange(Sender: TObject);
var
  vTheme: TsgcUITheme;
begin
  if chkDark.IsChecked then
  begin
    vTheme := utDark;
    rctRoot.Fill.Color := CS_BACKGROUND_DARK;
    lblInfo.TextSettings.FontColor := TAlphaColors.White;
    lblSmartPaste.TextSettings.FontColor := TAlphaColors.White;
  end
  else
  begin
    vTheme := utLight;
    rctRoot.Fill.Color := CS_BACKGROUND_LIGHT;
    lblInfo.TextSettings.FontColor := TAlphaColors.Black;
    lblSmartPaste.TextSettings.FontColor := TAlphaColors.Black;
  end;
  Gantt.Theme := vTheme;
  Scheduler.Theme := vTheme;
  Kanban.Theme := vTheme;
end;

procedure TFormMain.DoSelectProvider;
begin
  // the canned provider stands for any LLM call (your own OnRequest, or
  // TsgcUIAIChatProvider of the sgcWebSockets bridge); without a provider
  // the rule parser reads "Name: value" lines
  if chkAIProvider.IsChecked then
  begin
    Gantt.AIProvider := CannedProvider;
    Scheduler.AIProvider := CannedProvider;
    Kanban.AIProvider := CannedProvider;
  end
  else
  begin
    Gantt.AIProvider := nil;
    Scheduler.AIProvider := nil;
    Kanban.AIProvider := nil;
  end;
end;

function TFormMain.DoPasteMeeting(const aText: string): Boolean;
begin
  // the buttons paste synchronously and always add a meeting in the
  // scheduler; Ctrl+Shift+V pastes in the background into the view that
  // has the focus and fills its selected item when there is one
  FSmartPasteView := Scheduler;
  Result := Scheduler.SmartPaste(aText, pspNew);
  DoShowSmartPasteResult(Scheduler, Result);
end;

procedure TFormMain.DoShowSmartPasteResult(aView: TsgcPlannerFMXView;
  aOk: Boolean);
var
  oItem: TsgcPlannerItem;
begin
  oItem := nil;
  if aOk then
    oItem := PlannerData.FindItem(PlannerData.SelectedId);
  if oItem <> nil then
  begin
    // show the week of the meeting
    Scheduler.Date := oItem.Start;
    lblSmartPaste.Text := Format('Smart Paste: "%s" on %s from %s to %s. ' +
      'Undo takes it back.', [oItem.Title, FormatDateTime('ddd d mmm',
      oItem.Start), FormatDateTime('hh:nn', oItem.Start),
      FormatDateTime('hh:nn', oItem.Finish)]);
  end
  else if aView.SmartPasteLastError <> '' then
    lblSmartPaste.Text := 'Smart Paste refused: ' + aView.SmartPasteLastError
  else
    lblSmartPaste.Text := 'Smart Paste: nothing to paste';
end;

function TFormMain.DoRenderPNG(aKind: TsgcPlannerRendererViewKind): TBytes;
var
  oRenderer: TsgcPlannerRenderer;
  oStream: TBytesStream;
begin
  // the headless renderer draws what a control shows: the options of the
  // control are copied from its view model
  oRenderer := TsgcPlannerRenderer.Create(nil);
  oStream := TBytesStream.Create;
  try
    oRenderer.Data := PlannerData;
    oRenderer.View := aKind;
    oRenderer.Width := 900;
    oRenderer.Height := 500;
    oRenderer.Date := DoBaseDate;
    oRenderer.SchedulerOptions.Assign(Scheduler.SchedulerView);
    oRenderer.GanttOptions.Assign(Gantt.GanttView);
    oRenderer.KanbanOptions.Assign(Kanban.KanbanView);
    oRenderer.SaveToPNG(oStream);
    Result := Copy(oStream.Bytes, 0, oStream.Size);
  finally
    oStream.Free;
    oRenderer.Free;
  end;
end;

{ ... truncated, see the full demo at Planner/Delphi/PlannerFMX/frmMain.pas }
```

