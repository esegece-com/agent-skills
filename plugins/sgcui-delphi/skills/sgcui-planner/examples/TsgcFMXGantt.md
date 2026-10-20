# TsgcFMXGantt - Example

Extracted from `frmMain.pas` in the **Planner/Delphi/PlannerFMX** demo: the interface `uses` clause, the `TsgcFMXGantt` instance declarations and the routines that use them.

API reference: [TsgcFMXGantt](../reference/api/TsgcFMXGantt.md)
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

    Gantt: TsgcFMXGantt;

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

procedure TFormMain.btnZoomInClick(Sender: TObject);
begin
  Gantt.ZoomIn;
end;

procedure TFormMain.btnZoomOutClick(Sender: TObject);
begin
  Gantt.ZoomOut;
end;

procedure TFormMain.btnFitClick(Sender: TObject);
begin
  Gantt.ZoomToFit;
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

procedure TFormMain.DoRunSmartPasteChecks;
var
  oItem: TsgcPlannerItem;
  vCount: Integer;
  vId: string;
  vEnd: Cardinal;
begin
  // 7. Smart Paste
  PlannerData.SelectedId := '';
  vCount := PlannerData.Items.Count;
  DoCheck('Ctrl+Shift+V is on in the three views', Gantt.SmartPasteShortcut
    and Scheduler.SmartPasteShortcut and Kanban.SmartPasteShortcut);
  // "Name: value" lines without a provider: the rule parser
  btnSampleLinesClick(nil);
  DoCheck('the lines sample runs without a provider',
    (Gantt.AIProvider = nil) and (Scheduler.AIProvider = nil) and
    (Kanban.AIProvider = nil));
  vId := PlannerData.SelectedId;
  oItem := PlannerData.FindItem(vId);
  DoCheck('rules: Smart Paste adds a meeting',
    (PlannerData.Items.Count = vCount + 1) and (oItem <> nil));
  if oItem <> nil then
  begin
    DoCheck('rules: the title, the start and the finish',
      (oItem.Title = 'Budget review') and DoSameMinute(oItem.Start,
      DoAt(4, 10, 0)) and DoSameMinute(oItem.Finish, DoAt(4, 11, 0)));
    DoCheck('rules: the people become resource ids',
      oItem.Resources = 'ben,carla');
    DoCheck('rules: the tags and the notes', (oItem.Tags = 'finance') and
      (oItem.Notes = 'Bring the numbers of the quarter'));
  end;
  DoCheck('rules: the status line shows the meeting',
    Pos('"Budget review"', lblSmartPaste.Text) > 0);
  DoCheck('rules: Undo is ready', Scheduler.SmartPasteCanUndo);
  btnSmartPasteUndoClick(nil);
  DoCheck('Undo removes the meeting', (PlannerData.Items.Count = vCount) and
    (PlannerData.FindItem(vId) = nil));

  // a free text e-mail: the canned AI provider answers it
  btnSampleMailClick(nil);
  DoCheck('the e-mail sample uses the canned AI provider',
    (Gantt.AIProvider = CannedProvider) and
    (Scheduler.AIProvider = CannedProvider) and
    (Kanban.AIProvider = CannedProvider));
  vId := PlannerData.SelectedId;
  oItem := PlannerData.FindItem(vId);
  DoCheck('AI: Smart Paste adds a meeting',
    (PlannerData.Items.Count = vCount + 1) and (oItem <> nil));
  if oItem <> nil then
  begin
    DoCheck('AI: the title, the start and the finish',
      (oItem.Title = 'Launch checklist review') and
      DoSameMinute(oItem.Start, DoAt(3, 15, 0)) and
      DoSameMinute(oItem.Finish, DoAt(3, 16, 30)));
    DoCheck('AI: Ana and Ben join', oItem.Resources = 'ana,ben');
    DoCheck('AI: the notes', oItem.Notes = 'Room 2B');
  end;
  btnSmartPasteUndoClick(nil);
  DoCheck('Undo removes the AI meeting', (PlannerData.Items.Count = vCount)
    and (PlannerData.FindItem(vId) = nil));

  // in the background, the way Ctrl+Shift+V pastes
  PlannerData.SelectedId := '';
  FSmartPasteView := Scheduler;
  DoCheck('SmartPasteAsync starts', Scheduler.SmartPasteAsync(CS_SAMPLE_MAIL,
    pspNew));
  tmrSmartPaste.Enabled := True;
  vEnd := TThread.GetTickCount + 10000;
  while tmrSmartPaste.Enabled and (TThread.GetTickCount < vEnd) do
    DoPump(20);
  DoCheck('the background paste adds the meeting and the status line ' +
    'shows it', (PlannerData.Items.Count = vCount + 1) and
    (Pos('"Launch checklist review"', lblSmartPaste.Text) > 0));
  btnSmartPasteUndoClick(nil);
  DoCheck('Undo after the background paste',
    PlannerData.Items.Count = vCount);

  // a text without a title is refused
  chkAIProvider.IsChecked := False;
  DoSelectProvider;
  DoCheck('a text without a title is refused',
    not DoPasteMeeting('Hello, see you soon'));
  DoCheck('the refusal sets SmartPasteLastError',
    Scheduler.SmartPasteLastError <> '');
  DoCheck('the status line shows SmartPasteLastError',
    (Scheduler.SmartPasteLastError <> '') and
    (Pos(Scheduler.SmartPasteLastError, lblSmartPaste.Text) > 0));
  DoCheck('the refused text adds nothing', PlannerData.Items.Count = vCount);
end;

{ ... truncated, see the full demo at Planner/Delphi/PlannerFMX/frmMain.pas }
```

