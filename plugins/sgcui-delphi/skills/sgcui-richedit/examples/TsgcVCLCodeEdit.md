# TsgcVCLCodeEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/CodeEditor** demo: the interface `uses` clause, the `TsgcVCLCodeEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLCodeEdit](../reference/api/TsgcVCLCodeEdit.md)
Source demo: `RichEdit/Delphi/CodeEditor` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, Spin,
  // sgc
  sgcUICore_Theme, sgcUICore_ISA101, sgcUICore_Lang, sgcRichEdit_Code_Types,
  sgcRichEdit_Code_Highlighter, sgcRichEdit_Code_VCL;

    edtCode: TsgcVCLCodeEdit;

procedure TFormMain.DoLoadFile(const aFileName: string);
var
  vStart: Cardinal;
begin
  vStart := GetTickCount;
  // with Language empty LoadFromFile picks the highlighter of the extension
  edtCode.Language := '';
  edtCode.LoadFromFile(aFileName);
  DoSelectLanguage;
  DoMessage(Format('%s loaded in %d ms', [ExtractFileName(aFileName),
    Integer(GetTickCount - vStart)]));
end;

procedure TFormMain.DoSelectLanguage;
begin
  if edtCode.Language = '' then
    cbLanguage.ItemIndex := 0
  else
    cbLanguage.ItemIndex := cbLanguage.Items.IndexOf
      (edtCode.Controller.Highlighter.DisplayName);
  DoUpdateStatus;
end;

procedure TFormMain.DoUpdateStatus;
var
  vPos: TsgcCodePos;
begin
  vPos := edtCode.CaretPos;
  sbStatus.Panels[0].Text := Format('Ln %d, Col %d',
    [vPos.Line + 1, vPos.Col + 1]);
  if edtCode.Language = '' then
    sbStatus.Panels[1].Text := CS_PLAIN_TEXT
  else
    sbStatus.Panels[1].Text := edtCode.Controller.Highlighter.DisplayName;
  sbStatus.Panels[2].Text := CS_ENCODINGS[edtCode.Encoding];
  sbStatus.Panels[3].Text := CS_LINE_ENDINGS[edtCode.LineEnding];
  if edtCode.Modified then
    sbStatus.Panels[4].Text := 'Modified'
  else
    sbStatus.Panels[4].Text := '';
  sbStatus.Panels[5].Text := FormatFloat('#,##0', edtCode.LineCount)
    + ' lines';
end;

procedure TFormMain.cbLanguageChange(Sender: TObject);
begin
  // Language takes the registry name or the display name, '' is plain text
  if cbLanguage.ItemIndex <= 0 then
    edtCode.Language := ''
  else
    edtCode.Language := cbLanguage.Text;
  DoUpdateStatus;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  if dlgSave.Execute then
  begin
    edtCode.SaveToFile(dlgSave.FileName);
    DoUpdateStatus;
    DoMessage('Saved ' + ExtractFileName(dlgSave.FileName));
  end;
end;

procedure TFormMain.btnGenerateClick(Sender: TObject);
var
  vText: string;
  vStart, vGenerate, vLoad: Cardinal;
begin
  Screen.Cursor := crHourGlass;
  try
    vStart := GetTickCount;
    vText := DoGeneratePascal;
    vGenerate := GetTickCount - vStart;
    vStart := GetTickCount;
    edtCode.Language := 'Pascal';
    edtCode.Text := vText;
    vLoad := GetTickCount - vStart;
  finally
    Screen.Cursor := crDefault;
  end;
  cbSample.ItemIndex := -1;
  DoSelectLanguage;
  DoMessage(Format('%s lines: generated in %d ms, loaded in %d ms',
    [FormatFloat('#,##0', edtCode.LineCount), Integer(vGenerate),
    Integer(vLoad)]));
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

procedure TFormMain.btnFoldAllClick(Sender: TObject);
begin
  edtCode.FoldAll;
end;

procedure TFormMain.btnUnfoldAllClick(Sender: TObject);
begin
  edtCode.UnfoldAll;
end;

procedure TFormMain.chkLineNumbersClick(Sender: TObject);
begin
  edtCode.ShowLineNumbers := chkLineNumbers.Checked;
end;

procedure TFormMain.chkFoldingClick(Sender: TObject);
begin
  edtCode.ShowFolding := chkFolding.Checked;
end;

procedure TFormMain.chkWhitespaceClick(Sender: TObject);
begin
  edtCode.ShowWhitespace := chkWhitespace.Checked;
end;

procedure TFormMain.chkCurrentLineClick(Sender: TObject);
begin
  edtCode.HighlightCurrentLine := chkCurrentLine.Checked;
end;

procedure TFormMain.chkInsertSpacesClick(Sender: TObject);
begin
  edtCode.InsertSpaces := chkInsertSpaces.Checked;
end;

procedure TFormMain.seTabSizeChange(Sender: TObject);
begin
  if seTabSize.Value > 0 then
    edtCode.TabSize := seTabSize.Value;
end;

procedure TFormMain.seFontSizeChange(Sender: TObject);
begin
  if seFontSize.Value > 0 then
    edtCode.FontSize := seFontSize.Value;
end;

procedure TFormMain.edtCodeChange(Sender: TObject);
begin
  DoUpdateStatus;
end;

```

