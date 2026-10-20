# TsgcVCLDBRichEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/DataAware** demo: the interface `uses` clause, the `TsgcVCLDBRichEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLDBRichEdit](../reference/api/TsgcVCLDBRichEdit.md)
Source demo: `RichEdit/Delphi/DataAware` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  StdCtrls, ExtCtrls, DB, DBClient, Grids, DBGrids, DBCtrls,
  // sgc
  sgcRichEdit_Types, sgcRichEdit_Formats, sgcRichEdit_VCL, sgcRichEdit_VCL_DB,
  sgcRichEdit_HTML, sgcRichEdit_HTML_Writer, sgcRichEdit_RTF_Reader,
  sgcRichEdit_RTF_Writer;

    FEditor: TsgcVCLDBRichEdit;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // the data-aware rich editor fills the right side over the raw memo
  FEditor := TsgcVCLDBRichEdit.Create(Self);
  FEditor.Parent := pnlRight;
  FEditor.Align := alClient;
  FEditor.OnChange := OnEditorChange;
  DoCreateData;
  FEditor.DataSource := dsNotes;
  FEditor.DataField := 'NOTE';
  cmbFormat.ItemIndex := 0;
  FReady := True;
  memLog.Lines.Clear;
  DoLog('Ready: ' + IntToStr(cdsNotes.RecordCount) + ' notes');
  DoShowRaw;
  DoShowModified;
  // hidden switch used by the build verification: /test [file.txt] (or
  // --test, -test) runs the checks, writes one PASS / FAIL line per check to
  // the file and exits with the failure count
  if (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test')) then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'dataaware_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoCreateData;
var
  oField: TField;
  vJSON: string;
begin
  // persistent fields created in code, so the dataset can hold the
  // calculated STORED column (the format of the stored note)
  oField := TIntegerField.Create(cdsNotes);
  oField.FieldName := 'ID';
  oField.DisplayWidth := 3;
  oField.DataSet := cdsNotes;
  oField := TStringField.Create(cdsNotes);
  oField.FieldName := 'TITLE';
  oField.Size := 40;
  oField.DisplayLabel := 'Title';
  oField.DisplayWidth := 22;
  oField.DataSet := cdsNotes;
  oField := TStringField.Create(cdsNotes);
  oField.FieldName := 'STORED';
  oField.FieldKind := fkCalculated;
  oField.Size := 10;
  oField.DisplayLabel := 'Stored as';
  oField.DisplayWidth := 9;
  oField.DataSet := cdsNotes;
  // the rich text: a memo field, edited in the rich editor only
  oField := TMemoField.Create(cdsNotes);
  oField.FieldName := 'NOTE';
  oField.Visible := False;
  oField.DataSet := cdsNotes;
  cdsNotes.CreateDataSet;
  // note 1 in the native JSON format: the editor (not bound yet) converts
  // the HTML
  FEditor.LoadFromString(CS_NOTE_MEETING, refHTML);
  vJSON := FEditor.SaveToString(refJSON);
  FEditor.Clear;
  cdsNotes.DisableControls;
  try
    DoAddNote(1, 'Meeting notes', vJSON);
    DoAddNote(2, 'Release plan', CS_NOTE_RELEASE);
    DoAddNote(3, 'Product page', CS_NOTE_PRODUCT);
    DoAddNote(4, 'Reminder', CS_NOTE_PLAIN);
    DoAddNote(5, 'Empty note', Null);
    cdsNotes.First;
  finally
    cdsNotes.EnableControls;
  end;
end;

procedure TFormMain.DoShowModified;
begin
  lblModified.Caption := 'Modified: ' + BoolToStr(FEditor.Modified, True);
end;

procedure TFormMain.cmbFormatChange(Sender: TObject);
begin
  if (cmbFormat.ItemIndex < 0) or (cmbFormat.ItemIndex > High(CS_FIELD_FORMATS))
  then
    Exit;
  // the format of the next write; Auto writes the format that was read
  FEditor.FieldFormat := CS_FIELD_FORMATS[cmbFormat.ItemIndex];
  DoLog('FieldFormat: ' + cmbFormat.Text);
end;

procedure TFormMain.DoReplaceText(const aText: string);
begin
  // what a user does: select everything in the editor and type
  FEditor.SetFocus;
  FEditor.SelectAll;
  FEditor.Controller.TypeText(aText);
  DoPump(50);
end;

procedure TFormMain.DoRunChecks;
begin
  // note 1: JSON
  cdsNotes.First;
  DoPump(100);
  DoCheck('JSON note shown', Pos('Meeting notes', FEditor.PlainText) > 0);
  DoCheck('JSON note stored as JSON', sgcRichDetectFormatText(DoNote)
    = refJSON);
  DoCheck('not modified after a load', not FEditor.Modified);
  // note 2: RTF, edited through the editor and posted in RTF (Auto)
  cdsNotes.Next;
  DoPump(100);
  DoCheck('RTF note shown', Pos('Release plan', FEditor.PlainText) > 0);
  DoReplaceText('Edited release plan');
  DoCheck('typing puts the dataset in edit mode', cdsNotes.State = dsEdit);
  DoCheck('typing marks the editor modified', FEditor.Modified);
  cdsNotes.Post;
  DoPump(50);
  DoCheck('post stores the edit', Pos('Edited release plan', DoNote) > 0);
  DoCheck('Auto writes the format read (RTF)', Copy(DoNote, 1, 5) = '{\rtf');
  DoCheck('not modified after the post', not FEditor.Modified);
  // note 3: HTML, written with FieldFormat HTML
  cdsNotes.Next;
  DoPump(100);
  DoCheck('HTML note shown', Pos('rich text', FEditor.PlainText) > 0);
  cmbFormat.ItemIndex := 2;
  cmbFormatChange(nil);
  DoReplaceText('Short product page');
  cdsNotes.Post;
  DoPump(50);
  DoCheck('FieldFormat HTML stores HTML', (Pos('<', DoNote) > 0) and
    (Pos('Short product page', DoNote) > 0));
  cmbFormat.ItemIndex := 0;
  cmbFormatChange(nil);
  // note 4: plain text, the edit is cancelled
  cdsNotes.Next;
  DoPump(100);
  DoCheck('text note shown', Pos('toner', FEditor.PlainText) > 0);
  DoReplaceText('Dropped');
  cdsNotes.Cancel;
  DoPump(50);
  DoCheck('cancel keeps the field', (Pos('Dropped', DoNote) = 0) and
    (Pos('toner', DoNote) > 0));
  DoCheck('cancel reloads the editor', Pos('toner', FEditor.PlainText) > 0);
  // note 5: null
  cdsNotes.Next;
  DoPump(100);
  DoCheck('null note is empty', Trim(FEditor.PlainText) = '');
end;

```

