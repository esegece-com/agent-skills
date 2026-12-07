# TsgcFMXCodeEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/FMX/CodeEditor** demo: the interface `uses` clause, the `TsgcFMXCodeEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXCodeEdit](../reference/api/TsgcFMXCodeEdit.md)
Source demo: `RichEdit/FMX/CodeEditor` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Diagnostics, FMX.Types, FMX.Controls, FMX.Forms, FMX.Dialogs,
  FMX.StdCtrls, FMX.Layouts, FMX.ListBox,
{$IFDEF DXE7}
  FMX.Controls.Presentation, FMX.EditBox, FMX.SpinBox,
{$ELSE}
  FMX.Edit,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_ISA101, sgcUICore_Lang,
  sgcRichEdit_Code_Types, sgcRichEdit_Code_Highlighter, sgcRichEdit_Code_Fold,
  sgcRichEdit_Code_Editor, sgcRichEdit_Code_FMX;

    edtCode: TsgcFMXCodeEdit;

function TFormMain.DoLanguageCaption: string;
var
  vClass: TsgcCodeHighlighterClass;
begin
  vClass := sgcFindCodeHighlighter(edtCode.Language);
  if vClass = nil then
    Result := 'Plain text'
  else
    Result := vClass.DisplayName;
end;

procedure TFormMain.DoUpdateStatus;
var
  vPos: TsgcCodePos;
  vModified: string;
begin
  vPos := edtCode.CaretPos;
  if edtCode.Modified then
    vModified := 'Modified'
  else
    vModified := 'Not modified';
  lblStatus.Text := Format('Ln %d, Col %d    %s    %s    %s    %s    %s lines',
    [vPos.Line + 1, vPos.Col + 1, DoLanguageCaption,
    CS_ENCODINGS[edtCode.Encoding], CS_LINE_ENDINGS[edtCode.LineEnding],
    vModified, FormatFloat('#,##0', edtCode.LineCount)]);
end;

procedure TFormMain.DoSyncLanguage;
var
  i, vIndex: Integer;
begin
  vIndex := 0;
  for i := 0 to sgcCodeHighlighterCount - 1 do
    if SameText(sgcCodeHighlighterClass(i).LanguageName, edtCode.Language) then
      vIndex := i + 1;
  FLoading := True;
  try
    cbLanguage.ItemIndex := vIndex;
  finally
    FLoading := False;
  end;
end;

procedure TFormMain.DoLoadSample(aIndex: Integer);
var
  vFile: string;
begin
  vFile := ExtractFilePath(ParamStr(0)) + 'samples' + PathDelim +
    CS_SAMPLES[aIndex];
  if not FileExists(vFile) then
  begin
    lblLoad.Text := 'Sample file not found: ' + vFile;
    Exit;
  end;
  FLoading := True;
  try
    edtCode.Language := CS_SAMPLE_LANGUAGES[aIndex];
    edtCode.LoadFromFile(vFile);
  finally
    FLoading := False;
  end;
  DoSyncLanguage;
  lblLoad.Text := CS_SAMPLES[aIndex];
  DoUpdateStatus;
end;

procedure TFormMain.cbLanguageChange(Sender: TObject);
begin
  if FLoading then
    Exit;
  if cbLanguage.ItemIndex <= 0 then
    edtCode.Language := ''
  else
    edtCode.Language := sgcCodeHighlighterClass(cbLanguage.ItemIndex - 1)
      .LanguageName;
  DoUpdateStatus;
end;

procedure TFormMain.btnOpenClick(Sender: TObject);
begin
  if not dlgOpen.Execute then
    Exit;
  FLoading := True;
  try
    // an empty Language makes LoadFromFile pick the highlighter of the
    // file extension
    edtCode.Language := '';
    edtCode.LoadFromFile(dlgOpen.FileName);
  finally
    FLoading := False;
  end;
  DoSyncLanguage;
  lblLoad.Text := ExtractFileName(dlgOpen.FileName);
  DoUpdateStatus;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  if not dlgSave.Execute then
    Exit;
  edtCode.SaveToFile(dlgSave.FileName);
  lblLoad.Text := 'Saved ' + ExtractFileName(dlgSave.FileName);
  DoUpdateStatus;
end;

procedure TFormMain.btnGenerateClick(Sender: TObject);
var
  vWatch: TStopwatch;
  vText: string;
  vGenerate, vLoad: Int64;
begin
  vWatch := TStopwatch.StartNew;
  vText := DoGeneratePascal;
  vGenerate := vWatch.ElapsedMilliseconds;
  vWatch := TStopwatch.StartNew;
  FLoading := True;
  try
    edtCode.Language := 'Pascal';
    edtCode.Text := vText;
  finally
    FLoading := False;
  end;
  vLoad := vWatch.ElapsedMilliseconds;
  DoSyncLanguage;
  lblLoad.Text := Format('%s lines: generated in %d ms, loaded in %d ms',
    [FormatFloat('#,##0', edtCode.LineCount), vGenerate, vLoad]);
  DoUpdateStatus;
end;

procedure TFormMain.btnFindClick(Sender: TObject);
begin
  edtCode.ShowFindBar(cxwFind);
end;

procedure TFormMain.btnReplaceClick(Sender: TObject);
begin
  edtCode.ShowFindBar(cxwReplace);
end;

procedure TFormMain.btnGoToLineClick(Sender: TObject);
begin
  edtCode.ShowFindBar(cxwGoToLine);
end;

procedure TFormMain.chkLineNumbersChange(Sender: TObject);
begin
  edtCode.ShowLineNumbers := chkLineNumbers.IsChecked;
end;

procedure TFormMain.chkFoldingChange(Sender: TObject);
begin
  edtCode.ShowFolding := chkFolding.IsChecked;
end;

procedure TFormMain.chkWhitespaceChange(Sender: TObject);
begin
  edtCode.ShowWhitespace := chkWhitespace.IsChecked;
end;

procedure TFormMain.chkCurrentLineChange(Sender: TObject);
begin
  edtCode.HighlightCurrentLine := chkCurrentLine.IsChecked;
end;

procedure TFormMain.chkInsertSpacesChange(Sender: TObject);
begin
  edtCode.InsertSpaces := chkInsertSpaces.IsChecked;
end;

procedure TFormMain.sbTabSizeChange(Sender: TObject);
begin
  edtCode.TabSize := Round(sbTabSize.Value);
end;

procedure TFormMain.sbFontSizeChange(Sender: TObject);
begin
  edtCode.FontSize := sbFontSize.Value;
end;

procedure TFormMain.btnFoldAllClick(Sender: TObject);
begin
  edtCode.FoldAll;
end;

procedure TFormMain.btnUnfoldAllClick(Sender: TObject);
begin
  edtCode.UnfoldAll;
end;

procedure TFormMain.edtCodeChange(Sender: TObject);
begin
  // OnChange, OnSelectionChange and OnModifiedChange
  if not FLoading then
    DoUpdateStatus;
end;

procedure TFormMain.DoSettle;
var
  vWatch: TStopwatch;
begin
  // highlight slices and the fold rebuild until the work is done
  vWatch := TStopwatch.StartNew;
  while edtCode.Controller.Idle(50) and (vWatch.ElapsedMilliseconds < 30000) do
    ;
end;

procedure TFormMain.tmrTestTimer(Sender: TObject);
var
  oLog: TStringList;
  vWatch: TStopwatch;
  vName, vWord: string;
  vCount, i: Integer;
begin
  tmrTest.Enabled := False;
  FFailed := 0;
  oLog := TStringList.Create;
  try
    for i := 0 to High(CS_SAMPLES) do
    begin
      vName := CS_SAMPLE_LANGUAGES[i];
      vWord := CS_FIND_WORDS[i];
      DoLoadSample(i);
      DoSettle;
      DoCheck(oLog, 'load ' + vName, (edtCode.LineCount > 5) and
        SameText(edtCode.Language, vName), IntToStr(edtCode.LineCount)
        + ' lines');
      DoCheck(oLog, 'find ' + vName, edtCode.Find(vWord, []) and
        SameText(edtCode.SelText, vWord), '');
      vCount := edtCode.ReplaceAll(vWord, vWord + 'X', [cxfMatchCase]);
      DoCheck(oLog, 'replace ' + vName, (vCount > 0) and
        (Pos(vWord + 'X', edtCode.Text) > 0), IntToStr(vCount) + ' replaced');
    end;
    btnGenerateClick(nil);
    DoCheck(oLog, 'large file', edtCode.LineCount = CS_LARGE_LINES,
      lblLoad.Text);
    vWatch := TStopwatch.StartNew;
    DoSettle;
    edtCode.FoldAll;
    DoCheck(oLog, 'large file fold all', edtCode.Controller.Folding.Count > 0,
      IntToStr(edtCode.Controller.Folding.Count) + ' regions, ready in ' +
      IntToStr(vWatch.ElapsedMilliseconds) + ' ms');
    edtCode.GoToLine(CS_LARGE_LINES);
    DoCheck(oLog, 'large file go to line',
      edtCode.CaretPos.Line >= CS_LARGE_LINES - 2, '');
    if FFailed = 0 then
      oLog.Add('PASS summary, failed checks: 0')
    else
      oLog.Add('FAIL summary, failed checks: ' + IntToStr(FFailed));
    try
      oLog.SaveToFile(FTestFile);
    except
      // the exit code still reports the failures
    end;
  finally
    oLog.Free;
  end;
  System.ExitCode := FFailed;
  Application.Terminate;
end;

```

