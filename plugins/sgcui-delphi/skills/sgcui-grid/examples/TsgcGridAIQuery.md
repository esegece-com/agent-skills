# TsgcGridAIQuery - Example

Extracted from `frmMain.pas` in the **Grid/Delphi/AskYourGrid** demo: the interface `uses` clause, the `TsgcGridAIQuery` instance declarations and the routines that use them.

API reference: [TsgcGridAIQuery](../reference/api/TsgcGridAIQuery.md)
Source demo: `Grid/Delphi/AskYourGrid` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Variants,
{$IF CompilerVersion >= 20}
  pngimage,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcUICore_AI, sgcUICore_AI_VCL,
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_VCL, sgcGrid_AI, sgcGridWS_AI;

    GridQuery: TsgcGridAIQuery;

procedure TFormMain.DoSetMode(aMode: Integer);
var
  vBar: Boolean;
begin
  if rgEngine.ItemIndex <> aMode then
    rgEngine.ItemIndex := aMode;
  vBar := aMode = CS_MODE_BAR;
  // one engine at a time on the grid: the other one gives back the filter,
  // the sort and the highlights it applied
  if vBar then
    GridQuery.Reset
  else
    GridAI.Reset;
  QueryBar.Enabled := vBar;
  txtQuestion.Enabled := not vBar;
  cbExamples.Enabled := not vBar;
  btnAsk.Enabled := not vBar;
  btnReset.Enabled := not vBar;
  if vBar then
    lblExplanation.Caption := 'Type a question in the query bar and press ' +
      'Enter, or open its list for the suggestions'
  else
    lblExplanation.Caption := 'Type a question and click Ask, or pick an ' +
      'example';
  DoShowResult;
end;

procedure TFormMain.DoAsk(const aQuestion: string);
begin
  // Ask first removes what the previous question applied
  // LastExplanation has one line per operation; the label shows them on
  // one line
  if not GridQuery.Ask(aQuestion) then
    lblExplanation.Caption := 'Nothing applied. ' +
      StringReplace(Trim(GridQuery.LastExplanation), sLineBreak, '; ',
      [rfReplaceAll])
  else
    lblExplanation.Caption := StringReplace(Trim(GridQuery.LastExplanation),
      sLineBreak, '; ', [rfReplaceAll]);
  DoShowResult;
end;

procedure TFormMain.btnResetClick(Sender: TObject);
begin
  GridQuery.Reset;
  lblExplanation.Caption := 'Reset: every row, no sort, no highlight';
  DoShowResult;
end;

procedure TFormMain.GridQueryError(Sender: TObject; const aError: string);
begin
  lblExplanation.Caption := 'Error: ' + aError;
end;

procedure TFormMain.DoRunTest;
var
  i, vVolume: Integer;
  vSorted: Boolean;
begin
  FTestLines := TStringList.Create;
  try
    FTestCount := 0;
    FTestFailed := 0;
    DoCheck('the query bar is the engine at start',
      (rgEngine.ItemIndex = CS_MODE_BAR) and QueryBar.Enabled and
      not btnAsk.Enabled);
    // the bridge: TsgcGridAIQuery asked from the edit
    DoSetMode(CS_MODE_BRIDGE);
    DoCheck('the grid holds 200 rows', Grid.Data.ViewCount = CS_ROWS);
    // question 1: a filter, a sort and a highlight
    txtQuestion.Text :=
      'price greater than 100 sort by volume descending highlight change less than 0';
    btnAskClick(nil);
    FTestLines.Add('INFO ' + lblExplanation.Caption);
    DoCheck('question 1 keeps the rows with price > 100',
      Grid.Data.ViewCount = DoCountRows('', 100));
    vVolume := Grid.Columns.IndexOfField('volume');
    vSorted := True;
    for i := 1 to Grid.Data.ViewCount - 1 do
      if Grid.Data.Cells[i - 1, vVolume] < Grid.Data.Cells[i, vVolume] then
        vSorted := False;
    DoCheck('question 1 sorts by volume descending', vSorted);
    DoCheck('question 1 adds one highlight rule', Grid.FormatRules.Count = 1);
    DoCheck('the explanation names the filter',
      Pos('Price > 100', GridQuery.LastExplanation) > 0);
    // question 2 replaces question 1
    txtQuestion.Text := 'show only sector Tech and price greater than 200';
    btnAskClick(nil);
    FTestLines.Add('INFO ' + lblExplanation.Caption);
    DoCheck('question 2 keeps the Tech rows with price > 200',
      Grid.Data.ViewCount = DoCountRows('Tech', 200));
    DoCheck('question 2 removed the highlight of question 1',
      Grid.FormatRules.Count = 0);
    DoCheck('the row label follows the view',
      lblRows.Caption = Format('%d of %d rows', [DoCountRows('Tech', 200),
      CS_ROWS]));
    btnResetClick(nil);
    DoCheck('Reset shows every row again', Grid.Data.ViewCount = CS_ROWS);
    DoCheck('Reset removes the sort', Grid.Columns.FindByField('volume')
      .SortOrder = gsoNone);
    DoRunBarTest;
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestCount,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

