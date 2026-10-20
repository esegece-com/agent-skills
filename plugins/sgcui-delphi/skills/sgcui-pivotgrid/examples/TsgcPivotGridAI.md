# TsgcPivotGridAI - Example

Extracted from `frmMain.pas` in the **PivotGrid/Delphi/AskYourPivot** demo: the interface `uses` clause, the `TsgcPivotGridAI` instance declarations and the routines that use them.

API reference: [TsgcPivotGridAI](../reference/api/TsgcPivotGridAI.md)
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

    PivotAI: TsgcPivotGridAI;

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

function TFormMain.DoSelectProvider: TsgcUIAIProvider;
begin
  // an API key in the edit (Ollama runs locally and needs none): the
  // TsgcAIChat answers through ChatProvider; else the canned answers
  if (Trim(txtApiKey.Text) <> '') or
    (cbProvider.ItemIndex = Ord(aicpOllama)) then
  begin
    // the key is kept in memory only, as for the bridge
    Chat.Provider := TsgcAIChatProvider(cbProvider.ItemIndex);
    Chat.ChatOptions.Model := Trim(txtModel.Text);
    Chat.ChatOptions.ApiKey := Trim(txtApiKey.Text);
    Result := ChatProvider;
  end
  else
    Result := CannedProvider;
  PivotAI.Provider := Result;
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

procedure TFormMain.DoRunBarTest;
begin
  // the query bar on TsgcPivotGridAI, no API key: the canned provider
  // answers the suggestions, then Undo
  DoSetMode(CS_MODE_BAR);
  DoCheck('the bar mode disables the bridge controls', QueryBar.Enabled and
    not btnAsk.Enabled and not btnUndo.Enabled and not txtQuestion.Enabled);
  DoCheck('the query bar drives TsgcPivotGridAI', QueryBar.Target = PivotAI);
  DoCheck('the query bar lists the canned suggestions',
    QueryBar.Suggestions.Count = 5);
  DoCheck('the query bar shows the explanation line',
    QueryBar.ShowExplanation);
  DoCheck('nothing to undo before the first bar answer', not PivotAI.CanUndo);
  txtApiKey.Text := '';
  DoCheck('suggestion 1 is answered', DoBarAsk(CS_QUESTION_CATEGORY));
  DoCheck('without an API key the canned provider answers',
    PivotAI.Provider = CannedProvider);
  DoCheck('suggestion 1 puts Category on the rows',
    DoFieldName(pvaRow, 0) = 'Category');
  DoCheck('suggestion 1 keeps the sales total',
    Abs(DoGrandTotal - FTotalSales) < 1);
  DoCheck('the bar shows the explanation of the answer',
    QueryBar.Explanation = 'Sales by product category, one column per year.');
  DoCheck('the layout label follows the bar',
    Pos('Rows: Category.', lblLayout.Caption) = 1);
  DoCheck('the values of a bar answer get a number format',
    Grid.Pivot.Fields.FieldAt(pvaData, 0).DisplayFormat = '#,##0.##');
  DoCheck('Undo is possible after an answer', PivotAI.CanUndo);
  DoCheck('suggestion 2 is answered', DoBarAsk(CS_QUESTION_TOP));
  DoCheck('suggestion 2 shows the top 3 countries and Others',
    (DoFieldName(pvaRow, 0) = 'Country') and (DoTopLevelRows = 4));
  // Undo goes back to the layout of suggestion 1
  QueryBar.Undo;
  DoCheck('Undo restores the rows of suggestion 1',
    DoFieldName(pvaRow, 0) = 'Category');
  DoCheck('the layout label follows Undo',
    Pos('Rows: Category.', lblLayout.Caption) = 1);
  // the line shows the explanation the engine keeps for the restored layout
  FTestLines.Add('INFO bar after Undo: ' + QueryBar.Explanation);
  DoCheck('Undo shows the explanation of the restored layout',
    QueryBar.Explanation = PivotAI.LastExplanation);
  // the other canned suggestions are valid layouts too
  DoCheck('the average suggestion is answered',
    DoBarAsk(CS_QUESTION_AVERAGE));
  DoCheck('the average suggestion averages Quantity by Product and Channel',
    (DoFieldName(pvaRow, 0) = 'Product') and (DoFieldName(pvaColumn, 0)
    = 'Channel') and (DoFieldName(pvaData, 0) = 'Quantity'));
  DoCheck('the Europe suggestion is answered', DoBarAsk(CS_QUESTION_EUROPE));
  DoCheck('the Europe suggestion lists the 4 European countries',
    (DoFieldName(pvaRow, 0) = 'Country') and (DoFieldName(pvaFilter, 0)
    = 'Region') and (DoTopLevelRows = 4));
  // a question with no canned answer: the error shows in the bar
  DoBarAsk('what is the weather like');
  DoCheck('a question without a canned answer shows the error in the bar',
    (PivotAI.LastError <> '') and (QueryBar.Explanation = PivotAI.LastError));
  DoCheck('the rejected answer keeps the layout',
    DoFieldName(pvaRow, 0) = 'Country');
  // an API key in the edit: ChatProvider and the TsgcAIChat answer (only
  // the choice is checked, nothing is sent)
  txtApiKey.Text := 'test-key';
  DoSelectProvider;
  DoCheck('with an API key the TsgcAIChat answers',
    (PivotAI.Provider = ChatProvider) and (ChatProvider.Chat = Chat) and
    (Chat.ChatOptions.ApiKey = 'test-key'));
  txtApiKey.Text := '';
  Chat.ChatOptions.ApiKey := '';
  DoSelectProvider;
  DoCheck('without the key the canned provider is back',
    PivotAI.Provider = CannedProvider);
end;

```

