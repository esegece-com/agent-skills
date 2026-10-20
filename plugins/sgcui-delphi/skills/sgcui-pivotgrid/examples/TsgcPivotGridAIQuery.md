# TsgcPivotGridAIQuery - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/AskYourPivot** demo: the interface `uses` clause, the `TsgcPivotGridAIQuery` instance declarations and the routines that use them.

API reference: [TsgcPivotGridAIQuery](../reference/api/TsgcPivotGridAIQuery.md)
Source demo: `PivotGrid/Delphi/AskYourPivot` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Math,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcAI, sgcAI_Chat, sgcUICore_AI, sgcUICore_AI_VCL, sgcUICoreWS_AI,
  sgcPivotGrid_Types, sgcPivotGrid_Result, sgcPivotGrid_Fields,
  sgcPivotGrid_Engine, sgcPivotGrid_VCL, sgcPivotGrid_AI, sgcPivotGridWS_AI;

    Query: TsgcPivotGridAIQuery;
    FQuery: TsgcPivotGridAIQuery;

procedure TFormMain.FormCreate(Sender: TObject);
var
  vArg: string;
begin
  FQuery := Query;
  cbProvider.ItemIndex := Ord(aicpOpenAI);
  txtModel.Text := CS_MODELS[aicpOpenAI];
  DoLoadSales;
  DoCreateLayout;
  DoShowLayout;
  // the form follows PivotAI too (IsgcUIAIQueryObserver), to format the
  // values and update the layout label after every answer and Undo of the
  // query bar
  PivotAI.AddObserver(Self);
  DoSetMode(CS_MODE_BAR);
  // hidden switches used by the build verification, both with the canned
  // query:
  // /snapshot <file.png> asks a question, shows the prompt, saves the
  // window to a PNG file and exits;
  // /test [file.txt] (also -test and --test) asks the example questions
  // with the bridge, then the suggestions of the query bar with the canned
  // provider, writes one PASS / FAIL line per check to the file and exits
  // with the failure count
  if DoFindSwitch('snapshot', vArg) and (vArg <> '') then
  begin
    FSnapshotFile := vArg;
    DoUseCanned;
    tmrSnapshot.Enabled := True;
  end
  else if DoFindSwitch('test', vArg) then
  begin
    if vArg <> '' then
      FTestFile := vArg
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'askyourpivot_test.txt';
    DoUseCanned;
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoSetMode(aMode: Integer);
var
  vBar: Boolean;
begin
  if rgEngine.ItemIndex <> aMode then
    rgEngine.ItemIndex := aMode;
  vBar := aMode = CS_MODE_BAR;
  // the query bar or the classic controls of the bridge; the provider, the
  // model and the API key serve both
  QueryBar.Enabled := vBar;
  txtQuestion.Enabled := not vBar;
  cbExamples.Enabled := not vBar;
  btnAsk.Enabled := (not vBar) and not FQuery.Busy;
  btnUndo.Enabled := (not vBar) and FQuery.CanUndo;
  if vBar then
    lblExplanation.Caption := 'Ask in the query bar under this panel. ' +
      'With no API key the canned answers of its suggestions reply, ' +
      'nothing leaves the machine.'
  else
    lblExplanation.Caption := 'Type the API key, then a question, and ' +
      'click Ask, or pick an example';
  if memPrompt.Visible then
    DoShowPrompt;
end;

procedure TFormMain.QueryBarBeforeAsk(Sender: TObject; var aPrompt: string;
  var aAllow: Boolean);
begin
  // right before the bar asks: pick the provider from the API key edit
  if PivotAI.Busy then
  begin
    aAllow := False;
    Exit;
  end;
  DoSelectProvider;
  if memPrompt.Visible then
    DoShowPrompt;
end;

procedure TFormMain.DoUseCanned;
begin
  FCanned := TAskYourPivotCannedQuery.Create(Self);
  FCanned.PivotGrid := Grid;
  FCanned.OnApplied := QueryApplied;
  FCanned.OnError := QueryError;
  FQuery := FCanned;
end;

procedure TFormMain.DoAsk(const aQuestion: string);
begin
  if FQuery.Busy then
    Exit;
  if FQuery = Query then
  begin
    // the settings of the chat come from the edits; the API key is kept
    // in memory only, it is never written to the form file or to disk
    Chat.Provider := TsgcAIChatProvider(cbProvider.ItemIndex);
    Chat.ChatOptions.Model := Trim(txtModel.Text);
    Chat.ChatOptions.ApiKey := Trim(txtApiKey.Text);
    if Chat.ChatOptions.Model = '' then
    begin
      lblExplanation.Caption := 'Type the model of the provider first.';
      Exit;
    end;
    if (Chat.ChatOptions.ApiKey = '') and (Chat.Provider <> aicpOllama) then
    begin
      lblExplanation.Caption :=
        'Type the API key of the provider first. It is kept in memory only.';
      Exit;
    end;
  end;
  btnAsk.Enabled := False;
  lblExplanation.Caption := 'Asking the provider...';
  if memPrompt.Visible then
    DoShowPrompt;
  // the request runs in a worker thread; the answer is validated and
  // applied in the main thread, then OnApplied or OnError fires
  if not FQuery.AskAsync(aQuestion) then
    DoAskDone;
end;

procedure TFormMain.btnUndoClick(Sender: TObject);
begin
  if FQuery.Busy then
    Exit;
  FQuery.Undo;
  DoFormatValues;
  btnUndo.Enabled := False;
  lblExplanation.Caption := 'Undo: the layout from before the last answer';
  DoShowLayout;
end;

procedure TFormMain.DoShowPrompt;
var
  vPrompt: string;
begin
  // what is sent: the system message, the user message built from the
  // question and the fields (no row data) and the JSON schema
  if rgEngine.ItemIndex = CS_MODE_BAR then
    vPrompt := PivotAI.BuildPrompt(QueryBar.Text)
  else
    vPrompt := FQuery.BuildPrompt(txtQuestion.Text);
  memPrompt.Lines.Text := 'System message:' + sLineBreak +
    CS_SGC_PIVOT_AI_SYSTEM + sLineBreak + sLineBreak + 'User message:' +
    sLineBreak + vPrompt + sLineBreak + sLineBreak
    + 'JSON schema (' + CS_SGC_PIVOT_AI_SCHEMA_NAME + '):' + sLineBreak +
    CS_SGC_PIVOT_AI_SCHEMA;
end;

procedure TFormMain.QueryApplied(Sender: TObject);
begin
  DoFormatValues;
  lblExplanation.Caption := FQuery.LastExplanation;
  btnUndo.Enabled := True;
  DoAskDone;
end;

procedure TFormMain.QueryError(Sender: TObject; const aError: string);
begin
  // the layout is unchanged when the answer is rejected
  lblExplanation.Caption := 'Error: ' + aError;
  DoAskDone;
end;

function TFormMain.DoWaitIdle: Boolean;
var
  vStart: Cardinal;
begin
  // AskAsync applies the answer through Synchronize
  vStart := GetTickCount;
  while (FQuery.Busy or PivotAI.Busy) and (GetTickCount - vStart < 10000) do
  begin
    Application.ProcessMessages;
    CheckSynchronize;
    Sleep(5);
  end;
  Result := not (FQuery.Busy or PivotAI.Busy);
end;

{ ... truncated, see the full demo at PivotGrid/Delphi/AskYourPivot/frmMain.pas }
```

