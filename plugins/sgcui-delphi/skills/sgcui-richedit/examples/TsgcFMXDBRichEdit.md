# TsgcFMXDBRichEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/FMX/DataAware** demo: the interface `uses` clause, the `TsgcFMXDBRichEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXDBRichEdit](../reference/api/TsgcFMXDBRichEdit.md)
Source demo: `RichEdit/FMX/DataAware` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Memo,
{$IFDEF DXE8}
  FMX.ScrollBox,
{$ENDIF}
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  Data.DB, FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client,
  // sgc
  sgcRichEdit_Types, sgcRichEdit_Model, sgcRichEdit_Formats,
  sgcRichEdit_Commands, sgcRichEdit_FMX, sgcRichEdit_FMX_DB;

    DBRichEdit: TsgcFMXDBRichEdit;

procedure TFormMain.cdsNotesBeforePost(DataSet: TDataSet);
var
  vBody: string;
begin
  // Post writes a pending document first, so Body holds the stored format
  vBody := DataSet.FieldByName('Body').AsWideString;
  if Trim(vBody) = '' then
    DataSet.FieldByName('Kind').AsString := 'empty'
  else if DBRichEdit.FieldFormat = refMarkdown then
    DataSet.FieldByName('Kind').AsString := CS_FORMAT_NAMES[refMarkdown]
  else if DataSet.FieldByName('Kind').AsString <> CS_FORMAT_NAMES[refMarkdown]
  then
    DataSet.FieldByName('Kind').AsString := CS_FORMAT_NAMES
      [sgcRichDetectFormatText(vBody)];
end;

procedure TFormMain.cbFieldFormatChange(Sender: TObject);
begin
  if cbFieldFormat.ItemIndex < 0 then
    Exit;
  if cdsNotes.State in dsEditModes then
    cdsNotes.Post;
  // the binding reloads the current record in the new format
  DBRichEdit.FieldFormat := CS_FIELD_FORMATS[cbFieldFormat.ItemIndex];
end;

procedure TFormMain.btnNewClick(Sender: TObject);
begin
  if cdsNotes.State in dsEditModes then
    cdsNotes.Post;
  cdsNotes.Append;
  cdsNotes.FieldByName('ID').AsInteger := cdsNotes.RecordCount + 1;
  cdsNotes.FieldByName('Title').AsString := 'Note ' +
    IntToStr(cdsNotes.RecordCount + 1);
  cdsNotes.Post;
  DoFillList;
  if DBRichEdit.CanFocus then
    DBRichEdit.SetFocus;
end;

procedure TFormMain.DoRunTest;
begin
  FTestLines := TStringList.Create;
  try
    try
      DoCheck('four notes in the list', (cdsNotes.RecordCount = 4) and
        (lstNotes.Count = 4));
      lstNotes.ItemIndex := 0;
      DoCheck('JSON note loaded', (Pos('Project kickoff', DBRichEdit.PlainText)
        > 0) and (Copy(TrimLeft(DoStored), 1, 1) = '{'));
      lstNotes.ItemIndex := 1;
      DoCheck('RTF note loaded', (Pos('Release checklist', DBRichEdit.PlainText)
        > 0) and (Copy(DoStored, 1, 5) = '{\rtf'));
      lstNotes.ItemIndex := 2;
      DoCheck('HTML note loaded', (Pos('Customer letter', DBRichEdit.PlainText)
        > 0) and (Copy(TrimLeft(DoStored), 1, 1) = '<'));
      // an edit puts the dataset in edit mode, Save keeps the RTF format
      lstNotes.ItemIndex := 1;
      DBRichEdit.SelectAll;
      DBRichEdit.ExecuteCommand(recBold);
      DoCheck('an edit puts the dataset in edit mode', cdsNotes.State = dsEdit);
      btnPostClick(nil);
      DoCheck('Save writes RTF back', (cdsNotes.State = dsBrowse) and
        (Copy(DoStored, 1, 5) = '{\rtf') and (Pos('\b', DoStored) > 0));
      // the Markdown note: markup under Auto, formatting under Markdown
      lstNotes.ItemIndex := 3;
      DoCheck('Markdown note under Auto shows the markup',
        Pos('# Ideas', DBRichEdit.PlainText) > 0);
      cbFieldFormat.ItemIndex := 4;
      DoCheck('Markdown note under Markdown',
        (DBRichEdit.FieldFormat = refMarkdown) and
        (Pos('# Ideas', DBRichEdit.PlainText) = 0) and
        (Pos('Ideas', DBRichEdit.PlainText) > 0));
      cbFieldFormat.ItemIndex := 0;
      // new and delete
      btnNewClick(nil);
      DoCheck('New note', (cdsNotes.RecordCount = 5) and (lstNotes.Count = 5));
      btnDeleteClick(nil);
      DoCheck('Delete note', (cdsNotes.RecordCount = 4) and
        (lstNotes.Count = 4));
    except
      on E: Exception do
        DoCheck('unexpected ' + E.ClassName + ': ' + E.Message, False);
    end;
    FTestLines.Add(Format('RESULT: %d checks, %d failed', [FTestLines.Count,
      FTestFailed]));
    FTestLines.SaveToFile(FTestFile);
  finally
    FTestLines.Free;
    FTestLines := nil;
  end;
  ExitCode := FTestFailed;
end;

```

