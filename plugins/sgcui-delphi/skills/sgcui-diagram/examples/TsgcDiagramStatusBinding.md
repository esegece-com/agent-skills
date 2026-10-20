# TsgcDiagramStatusBinding - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/DiagramStudioFMX** demo: the interface `uses` clause, the `TsgcDiagramStatusBinding` instance declarations and the routines that use them.

API reference: [TsgcDiagramStatusBinding](../reference/api/TsgcDiagramStatusBinding.md)
Source demo: `Diagram/Delphi/DiagramStudioFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Dialogs, FMX.Edit,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_FMX, sgcDiagram_Types, sgcDiagram_Model,
  sgcDiagram_Palette, sgcDiagram_Layout, sgcDiagram_Stencil,
  sgcDiagram_Import, sgcDiagram_MindMap, sgcDiagram_Status, sgcDiagram_FMX;

    FStatus: TsgcDiagramStatusBinding;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FTesting := (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test'));
  FUpdating := True;
  try
    cbSample.Items.Add('Flowchart');
    cbSample.Items.Add('BPMN process');
    cbSample.Items.Add('Mind map');
    cbSample.Items.Add('Network status');
    cbSample.ItemIndex := CS_SAMPLE_FLOWCHART;
    cbTheme.Items.Add('Light');
    cbTheme.Items.Add('Dark');
    cbTheme.ItemIndex := CS_THEME_LIGHT;
    // the live feed waits for a click while the self test runs
    chkLive.IsChecked := not FTesting;
  finally
    FUpdating := False;
  end;
  // five stencil libraries, filtered by the search box on top
  palDiagram.Libraries.CommaText := CS_LIBRARIES;
  palDiagram.ShowSearch := True;
  vwDiagram.Diagram.DefaultConnectorKind := dgcOrthogonal;
  vwDiagram.MindMap.Layout.LevelGap := 70;
  vwDiagram.MindMap.Layout.SiblingGap := 14;
  // the status binding colours the network sample; it never touches the
  // document, the undo stack and the JSON stay as they are
  FStatus := TsgcDiagramStatusBinding.Create(Self);
  FStatus.KeySource := dskData;
  FStatus.View := vwDiagram;
  DoBuildRules;
  DoApplyTheme(utLight);
  DoLoadSample(CS_SAMPLE_FLOWCHART);
  // hidden switch used by the build verification (Windows):
  // /test [file.txt] (or --test, -test) drives the studio, writes one
  // PASS / FAIL line per check to the file and exits with the failure count
  if FTesting then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'diagramstudiofmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoLoadSample(aIndex: Integer);
begin
  // a sample replaces the diagram; Clear also empties the undo stack
  tmrStatus.Enabled := False;
  FStatus.Clear;
  FPool := nil;
  FRoot := nil;
  vwDiagram.Diagram.Clear;
  vwDiagram.MindMapMode := aIndex = CS_SAMPLE_MINDMAP;
  case aIndex of
    CS_SAMPLE_BPMN:
      DoBuildBPMN;
    CS_SAMPLE_MINDMAP:
      DoBuildMindMap;
    CS_SAMPLE_NETWORK:
      DoBuildNetwork;
  else
    DoBuildFlowchart;
  end;
  FStatus.Refresh;
  if aIndex = CS_SAMPLE_NETWORK then
  begin
    DoInitialValues;
    tmrStatus.Enabled := chkLive.IsChecked;
  end;
  DoFitView;
  DoUpdateStatus;
end;

procedure TFormMain.DoBuildRules;
var
  oRule: TsgcDiagramStatusRule;
begin
  // down: red and blinking; latency over 100 ms: amber; ok: green
  oRule := FStatus.Rules.Add;
  oRule.Field := 'status';
  oRule.Operator := dsoEqual;
  oRule.Value := 'down';
  oRule.Priority := 10;
  oRule.Fill := CS_RED_FILL;
  oRule.Stroke := CS_RED;
  oRule.StrokeWidth := 2;
  oRule.BadgeText := 'DOWN';
  oRule.BadgeColor := CS_RED;
  oRule.Blink := True;
  oRule := FStatus.Rules.Add;
  oRule.Field := 'latency';
  oRule.Operator := dsoGreater;
  oRule.Value := '100';
  oRule.Priority := 5;
  oRule.Fill := CS_AMBER_FILL;
  oRule.Stroke := CS_AMBER;
  oRule.StrokeWidth := 2;
  oRule.BadgeText := '{value} ms';
  oRule.BadgeColor := CS_AMBER;
  oRule := FStatus.Rules.Add;
  oRule.Field := 'status';
  oRule.Operator := dsoEqual;
  oRule.Value := 'ok';
  oRule.Fill := CS_GREEN_FILL;
  oRule.Stroke := CS_GREEN;
end;

procedure TFormMain.DoInitialValues;
begin
  // a fixed start: every device up, the firewall slow, switch B down
  FStatus.SetValues('{"internet":{"status":"ok","latency":24},' +
    '"fw1":{"status":"ok","latency":140},"rt1":{"status":"ok","latency":8},' +
    '"swA":{"status":"ok","latency":3},"swB":{"status":"down"},' +
    '"web1":{"status":"ok","latency":35},"db1":{"status":"ok","latency":12}}');
  FStatus.Flush;
end;

procedure TFormMain.tmrStatusTimer(Sender: TObject);
var
  vJSON, vStatus: string;
  i, vLatency: Integer;
begin
  // a batch of values for every device: mostly fast, sometimes slow, the
  // switch B outage comes and goes
  Inc(FTick);
  vJSON := '';
  for i := Low(CS_KEYS) to High(CS_KEYS) do
  begin
    vLatency := 5 + Random(60);
    if Random(6) = 0 then
      vLatency := 101 + Random(80);
    vStatus := 'ok';
    if (CS_KEYS[i] = 'swB') and (FTick mod 8 >= 6) then
      vStatus := 'down';
    if vJSON <> '' then
      vJSON := vJSON + ',';
    vJSON := vJSON + Format('"%s":{"status":"%s","latency":%d}',
      [CS_KEYS[i], vStatus, vLatency]);
  end;
  FStatus.SetValues('{' + vJSON + '}');
end;

procedure TFormMain.DoUpdateStatus;
var
  oDoc: TsgcDiagramDocument;
  vText: string;
begin
  oDoc := vwDiagram.Diagram;
  btnUndo.Enabled := oDoc.CanUndo;
  btnRedo.Enabled := oDoc.CanRedo;
  vText := Format('Shapes: %d    Connectors: %d    Selected: %d',
    [oDoc.Nodes.Count, oDoc.Connectors.Count, oDoc.Selection.Count]);
  if oDoc.CanUndo then
    vText := vText + '    Undo: ' + oDoc.UndoCaption;
  if vwDiagram.MindMapMode then
    vText := vText + '    Mind map: Tab adds a child, Enter a sibling';
  if tmrStatus.Enabled then
    vText := vText + Format('    Status updates: %d', [FStatus.FlushCount]);
  lblStatus.Text := vText;
  lblZoom.Text := IntToStr(Round(vwDiagram.Zoom * 100)) + '%';
end;

procedure TFormMain.ImportFile(const aFileName: string);
var
  oResult: TsgcDiagramImportResult;
begin
  // the import replaces the sample and is one undo step; the warnings list
  // what was simplified
  tmrStatus.Enabled := False;
  FStatus.Clear;
  FPool := nil;
  FRoot := nil;
  vwDiagram.Diagram.Clear;
  vwDiagram.MindMapMode := False;
  oResult := vwDiagram.ImportFromFile(aFileName);
  try
    DoFitView;
    DoUpdateStatus;
    lblStatus.Text := Format('Imported %d shapes and %d connectors, %d ' +
      'warnings', [oResult.NodeCount, oResult.ConnectorCount,
      oResult.Warnings.Count]);
  finally
    oResult.Free;
  end;
end;

{ ... truncated, see the full demo at Diagram/Delphi/DiagramStudioFMX/frmMain.pas }
```

