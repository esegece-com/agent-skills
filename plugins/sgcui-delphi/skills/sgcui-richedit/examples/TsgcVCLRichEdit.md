# TsgcVCLRichEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/Editor** demo: the interface `uses` clause, the `TsgcVCLRichEdit` instance declarations and the routines that use them.

API reference: [TsgcVCLRichEdit](../reference/api/TsgcVCLRichEdit.md)
Source demo: `RichEdit/Delphi/Editor` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Printers,
{$IF CompilerVersion >= 20}
  pngimage, jpeg, GIFImg,
{$ELSE}
  jpeg,
{$IFEND}
{$IF CompilerVersion >= 23}
  UITypes,
{$IFEND}
  // sgc
  sgcUICore_Lang, sgcToolbar_Model, sgcToolbar_VCL, sgcToolbar_Ribbon_Model,
  sgcToolbar_Ribbon_VCL, sgcRichEdit_Types, sgcRichEdit_Formats,
  sgcRichEdit_Commands, sgcRichEdit_Strings, sgcRichEdit_VCL,
  sgcRichEdit_HTML, sgcRichEdit_HTML_Writer, sgcRichEdit_Markdown,
  sgcRichEdit_RTF_Reader, sgcRichEdit_RTF_Writer, sgcRichEdit_DOCX;

    FEditor: TsgcVCLRichEdit;

procedure TFormMain.DoBuildEditor;
begin
  FEditor := TsgcVCLRichEdit.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := alClient;
  FEditor.BorderStyle := bsNone;
  // a click on a link opens it in the browser
  FEditor.AutoOpenLinks := True;
  FEditor.DocumentWidth := CS_PAGE_WIDTH;
  FEditor.OnChange := OnEditorChange;
  FEditor.OnSelectionChange := OnEditorSelectionChange;
end;

procedure TFormMain.DoLoadSample;
begin
  FEditor.LoadFromString(DoSampleHTML, refHTML);
  FEditor.Modified := False;
  FFileName := '';
  FFileFormat := refJSON;
  FDocName := 'Sample document';
  DoRefreshState;
  OnStatusTimer(nil);
end;

function TFormMain.DoCanDiscard: Boolean;
begin
  Result := True;
  if not FEditor.Modified then
    Exit;
  case MessageDlg('Save the changes to ' + FDocName + '?', mtConfirmation,
    [mbYes, mbNo, mbCancel], 0) of
    mrYes:
      Result := DoSave;
    mrNo:
      Result := True;
  else
    Result := False;
  end;
end;

procedure TFormMain.DoNew;
begin
  if not DoCanDiscard then
    Exit;
  FEditor.Clear;
  FEditor.Modified := False;
  FFileName := '';
  FFileFormat := refJSON;
  FDocName := 'Untitled';
  DoRefreshState;
  OnStatusTimer(nil);
end;

procedure TFormMain.DoOpen;
var
  oDialog: TOpenDialog;
begin
  if not DoCanDiscard then
    Exit;
  oDialog := TOpenDialog.Create(nil);
  try
    oDialog.Filter := CS_OPEN_FILTER;
    oDialog.Options := oDialog.Options + [ofFileMustExist];
    if not oDialog.Execute then
      Exit;
    // the format is detected from the content and the extension
    FFileFormat := FEditor.LoadFromFile(oDialog.FileName);
    FFileName := oDialog.FileName;
    FDocName := ExtractFileName(FFileName);
    FEditor.Modified := False;
    DoRefreshState;
    OnStatusTimer(nil);
  finally
    oDialog.Free;
  end;
end;

function TFormMain.DoSave: Boolean;
begin
  if (FFileName = '') or not(FFileFormat in [refJSON, refRTF, refHTML,
    refMarkdown, refText]) then
    Result := DoSaveAs
  else
  begin
    FEditor.SaveToFile(FFileName, FFileFormat);
    FEditor.Modified := False;
    DoUpdateCaption;
    Result := True;
  end;
end;

function TFormMain.DoSaveAs: Boolean;
var
  oDialog: TSaveDialog;
  vIndex: Integer;
  vName: string;
begin
  Result := False;
  oDialog := TSaveDialog.Create(nil);
  try
    oDialog.Filter := CS_SAVE_FILTER;
    oDialog.FilterIndex := 1;
    oDialog.Options := oDialog.Options + [ofOverwritePrompt];
    oDialog.FileName := ChangeFileExt(FDocName, '');
    if not oDialog.Execute then
      Exit;
    vIndex := oDialog.FilterIndex;
    if (vIndex < Low(CS_SAVE_FORMATS)) or (vIndex > High(CS_SAVE_FORMATS)) then
      vIndex := 1;
    // the filter gives the format; a name without extension gets one
    vName := oDialog.FileName;
    if ExtractFileExt(vName) = '' then
      vName := vName + CS_SAVE_EXT[vIndex];
    FEditor.SaveToFile(vName, CS_SAVE_FORMATS[vIndex]);
    FFileName := vName;
    FFileFormat := CS_SAVE_FORMATS[vIndex];
    FDocName := ExtractFileName(vName);
    FEditor.Modified := False;
    DoUpdateCaption;
    Result := True;
  finally
    oDialog.Free;
  end;
end;

procedure TFormMain.DoExportDOCX;
var
  oDialog: TSaveDialog;
begin
  oDialog := TSaveDialog.Create(nil);
  try
    oDialog.Filter := 'Word document (*.docx)|*.docx';
    oDialog.DefaultExt := 'docx';
    oDialog.Options := oDialog.Options + [ofOverwritePrompt];
    oDialog.FileName := ChangeFileExt(FDocName, '.docx');
    if oDialog.Execute then
      FEditor.SaveToFile(oDialog.FileName, refDOCX);
  finally
    oDialog.Free;
  end;
end;

procedure TFormMain.DoExportPDF;
var
  oDialog: TSaveDialog;
begin
  oDialog := TSaveDialog.Create(nil);
  try
    oDialog.Filter := 'PDF document (*.pdf)|*.pdf';
    oDialog.DefaultExt := 'pdf';
    oDialog.Options := oDialog.Options + [ofOverwritePrompt];
    oDialog.FileName := ChangeFileExt(FDocName, '.pdf');
    // a tagged PDF: headings, lists, tables and links keep their structure
    if oDialog.Execute then
      FEditor.ExportToPDF(oDialog.FileName, True);
  finally
    oDialog.Free;
  end;
end;

procedure TFormMain.DoPrint;
var
  oDialog: TPrintDialog;
begin
  oDialog := TPrintDialog.Create(nil);
  try
    if oDialog.Execute and (Printer.PrinterIndex >= 0) then
      FEditor.Print(Printer.Printers[Printer.PrinterIndex]);
  finally
    oDialog.Free;
  end;
end;

procedure TFormMain.DoUpdateCaption;
var
  vCaption: string;
begin
  vCaption := 'sgcRichEdit Editor: ' + FDocName;
  if FEditor.Modified then
    vCaption := vCaption + ' *';
  if Caption <> vCaption then
    Caption := vCaption;
end;

procedure TFormMain.DoExecute(aCommand: TsgcRichEditCommand);
begin
  FEditor.ExecuteCommand(aCommand);
  DoRefreshState;
end;

procedure TFormMain.DoExecute(aCommand: TsgcRichEditCommand;
  const aParam: TsgcRichCommandParam);
begin
  FEditor.ExecuteCommand(aCommand, aParam);
  DoRefreshState;
end;

procedure TFormMain.DoInsertImage;
var
  oDialog: TOpenDialog;
  oPicture: TPicture;
  oStream: TMemoryStream;
  vBytes: TsgcRichBytes;
  vExt, vMime: string;
  vParam: TsgcRichCommandParam;
begin
  oDialog := TOpenDialog.Create(nil);
  oPicture := TPicture.Create;
  oStream := TMemoryStream.Create;
  try
    oDialog.Title := sgcUIText(@S_SGC_RICHEDIT_DLG_IMAGE_TITLE);
    oDialog.Filter := sgcUIText(@S_SGC_RICHEDIT_DLG_IMAGE_FILES) +
      ' (*.png;*.jpg;*.jpeg;*.gif;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.bmp';
    oDialog.Options := oDialog.Options + [ofFileMustExist];
    if not oDialog.Execute then
      Exit;
    vExt := LowerCase(ExtractFileExt(oDialog.FileName));
    if vExt = '.png' then
      vMime := 'image/png'
    else if (vExt = '.jpg') or (vExt = '.jpeg') then
      vMime := 'image/jpeg'
    else if vExt = '.gif' then
      vMime := 'image/gif'
    else if vExt = '.bmp' then
      vMime := 'image/bmp'
    else
      Exit;
    // the pixel size from the VCL picture, the bytes are stored unchanged
    oPicture.LoadFromFile(oDialog.FileName);
    oStream.LoadFromFile(oDialog.FileName);
    SetLength(vBytes, oStream.Size);
    if oStream.Size > 0 then
      Move(oStream.Memory^, vBytes[0], oStream.Size);
    vParam := DoParam;
    vParam.Int1 := FEditor.Document.Images.Add(vMime, vBytes, oPicture.Width,
      oPicture.Height);
    // 96 dpi pixels to points, at most 450 points wide
    vParam.Value := oPicture.Width * 0.75;
    vParam.Value2 := oPicture.Height * 0.75;
    if vParam.Value > 450 then
    begin
      vParam.Value2 := vParam.Value2 * 450 / vParam.Value;
      vParam.Value := 450;
    end;
    vParam.Text := ExtractFileName(oDialog.FileName);
    DoExecute(recInsertImage, vParam);
  finally
    oStream.Free;
    oPicture.Free;
    oDialog.Free;
  end;
end;

procedure TFormMain.DoInsertLink;
var
  vURL: string;
  vParam: TsgcRichCommandParam;
begin
  vURL := FEditor.CommandState(recInsertLink).Text;
  if vURL = '' then
    vURL := 'https://';
  if not InputQuery(sgcUIText(@S_SGC_RICHEDIT_DLG_LINK_TITLE),
    sgcUIText(@S_SGC_RICHEDIT_DLG_LINK_URL), vURL) then
    Exit;
  vParam := DoParam;
  vParam.Text := vURL;
  DoExecute(recInsertLink, vParam);
end;

procedure TFormMain.DoSetZoom(aZoom: Double);
begin
  if aZoom < 0.5 then
    aZoom := 0.5;
  if aZoom > 4 then
    aZoom := 4;
  FEditor.Zoom := aZoom;
  DoUpdateStatus;
end;

{ ... truncated, see the full demo at RichEdit/Delphi/Editor/frmMain.pas }
```

