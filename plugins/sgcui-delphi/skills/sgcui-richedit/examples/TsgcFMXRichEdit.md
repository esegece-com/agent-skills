# TsgcFMXRichEdit - Example

Extracted from `frmMain.pas` in the **RichEdit/Delphi/EditorFMX** demo: the interface `uses` clause, the `TsgcFMXRichEdit` instance declarations and the routines that use them.

API reference: [TsgcFMXRichEdit](../reference/api/TsgcFMXRichEdit.md)
Source demo: `RichEdit/Delphi/EditorFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.TypInfo, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.Dialogs, FMX.StdCtrls,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcToolbar_FMX, sgcToolbar_Ribbon_Model, sgcToolbar_Ribbon_Controller,
  sgcToolbar_Ribbon_FMX, sgcRichEdit_Types, sgcRichEdit_Model,
  sgcRichEdit_Formats, sgcRichEdit_Commands, sgcRichEdit_FMX;

    RichEdit: TsgcFMXRichEdit;

procedure TFormMain.DoUpdateCommands;
var
  vCommand: TsgcRichEditCommand;
  vItem: TsgcRibbonItem;
  vState: TsgcRichCommandState;

  procedure DoValue(const aName: string; aCommand: TsgcRichEditCommand;
    aNumber: Boolean);
  var
    vText: string;
  begin
    vItem := DoItem(aName);
    if vItem = nil then
      Exit;
    vState := RichEdit.CommandState(aCommand);
    vItem.Enabled := vState.Enabled;
    if vState.Mixed then
      vText := ''
    else if aNumber then
    begin
      if vState.Value > 0 then
        vText := FormatFloat('0.#', vState.Value)
      else
        vText := '';
    end
    else
      vText := vState.Text;
    if vItem.Text <> vText then
      vItem.Text := vText;
  end;

begin
  FUpdating := True;
  try
    for vCommand := Low(TsgcRichEditCommand) to High(TsgcRichEditCommand) do
    begin
      vItem := DoItem(GetEnumName(TypeInfo(TsgcRichEditCommand),
        Ord(vCommand)));
      if vItem = nil then
        Continue;
      vState := RichEdit.CommandState(vCommand);
      if vItem.Enabled <> vState.Enabled then
        vItem.Enabled := vState.Enabled;
      if (vItem.Kind = rikToggle) and (vItem.Down <> vState.Checked) then
        vItem.Down := vState.Checked;
    end;
    DoValue('FontName', recFontName, False);
    DoValue('FontSize', recFontSize, True);
    DoValue('Style', recStyle, False);
    vItem := DoItem('FontColor');
    vItem.Enabled := RichEdit.CommandState(recFontColor).Enabled;
    vItem := DoItem('Highlight');
    vItem.Enabled := RichEdit.CommandState(recHighlight).Enabled;
  finally
    FUpdating := False;
  end;
end;

procedure TFormMain.DoUpdateZoom;
begin
  StatusBar.SetPanelText(CS_PANEL_ZOOM,
    IntToStr(Round(RichEdit.Zoom * 100)) + '%');
end;

procedure TFormMain.DoLoadSample;
begin
  RichEdit.AsHTML := SampleHTML;
  RichEdit.Modified := False;
  FFileName := '';
  DoUpdateCommands;
  DoSetMessage('Sample document loaded');
end;

procedure TFormMain.DoNew;
begin
  RichEdit.Clear;
  RichEdit.Modified := False;
  FFileName := '';
  DoSetMessage('New document');
end;

procedure TFormMain.DoOpen;
var
  vFormat: TsgcRichEditFormat;
begin
  dlgOpen.Filter := 'Supported documents|*.json;*.rtf;*.html;*.htm;*.md;' +
    '*.txt|' + CS_DOCUMENT_FILTER;
  dlgOpen.FilterIndex := 1;
  dlgOpen.FileName := '';
  if not dlgOpen.Execute then
    Exit;
  // Markdown is only read when asked for: the extension decides
  vFormat := RichEdit.LoadFromFile(dlgOpen.FileName,
    DoFormatOfFile(dlgOpen.FileName));
  RichEdit.Modified := False;
  FFileName := dlgOpen.FileName;
  DoSetMessage('Opened ' + ExtractFileName(FFileName) + ' (' + CS_FORMAT_NAMES
    [vFormat] + ')');
end;

procedure TFormMain.DoSaveAs;
var
  vFileName: string;
  vFormat: TsgcRichEditFormat;
begin
  dlgSave.Filter := CS_DOCUMENT_FILTER;
  dlgSave.FilterIndex := 1;
  dlgSave.DefaultExt := 'json';
  if FFileName <> '' then
    dlgSave.FileName := ChangeFileExt(ExtractFileName(FFileName), '')
  else
    dlgSave.FileName := 'Document';
  if not dlgSave.Execute then
    Exit;
  vFileName := dlgSave.FileName;
  vFormat := DoFormatOfFile(vFileName);
  if (vFormat = refAuto) and (dlgSave.FilterIndex >= Low(CS_DOCUMENT_EXT)) and
    (dlgSave.FilterIndex <= High(CS_DOCUMENT_EXT)) then
  begin
    vFileName := vFileName + CS_DOCUMENT_EXT[dlgSave.FilterIndex];
    vFormat := DoFormatOfFile(vFileName);
  end;
  if vFormat = refAuto then
    vFormat := refJSON;
  RichEdit.SaveToFile(vFileName, vFormat);
  RichEdit.Modified := False;
  FFileName := vFileName;
  DoSetMessage('Saved ' + ExtractFileName(vFileName) + ' (' + CS_FORMAT_NAMES
    [vFormat] + ')');
end;

procedure TFormMain.DoExportPDF;
begin
  dlgSave.Filter := 'PDF document (*.pdf)|*.pdf';
  dlgSave.FilterIndex := 1;
  dlgSave.DefaultExt := 'pdf';
  dlgSave.FileName := 'Document.pdf';
  if not dlgSave.Execute then
    Exit;
  // tagged PDF (PDF/UA structure) with the page settings of the document
  RichEdit.ExportToPDF(dlgSave.FileName);
  DoSetMessage('Exported ' + ExtractFileName(dlgSave.FileName));
end;

procedure TFormMain.DoExportPNG;
var
  vPages: Integer;
begin
  dlgSave.Filter := 'PNG image (*.png)|*.png';
  dlgSave.FilterIndex := 1;
  dlgSave.DefaultExt := 'png';
  dlgSave.FileName := 'Page1.png';
  if not dlgSave.Execute then
    Exit;
  // the first page at 144 DPI
  vPages := RichEdit.ExportToPNG(dlgSave.FileName, 0, 144);
  DoSetMessage('Exported page 1 of ' + IntToStr(vPages) + ' to ' +
    ExtractFileName(dlgSave.FileName));
end;

procedure TFormMain.DoInsertTable;
var
  vParam: TsgcRichCommandParam;
begin
  vParam := DoParam;
  vParam.Int1 := 3;
  vParam.Int2 := 3;
  if RichEdit.ExecuteCommand(recInsertTable, vParam) then
    DoSetMessage('Table of 3 x 3 cells inserted');
end;

procedure TFormMain.DoInsertImage;
var
  vBitmap: FMX.Graphics.TBitmap;
  vStream: TFileStream;
  vBytes: TsgcRichBytes;
  vPixelWidth, vPixelHeight: Integer;
  vParam: TsgcRichCommandParam;
  vMime: string;
begin
  // PNG and BMP are decoded by the renderer itself, JPEG and GIF by the
  // decoder that sgcRichEdit_FMX registers
  dlgOpen.Filter :=
    'Images (*.png;*.jpg;*.jpeg;*.gif;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.bmp';
  dlgOpen.FilterIndex := 1;
  dlgOpen.FileName := '';
  if not dlgOpen.Execute then
    Exit;
  vBitmap := FMX.Graphics.TBitmap.CreateFromFile(dlgOpen.FileName);
  try
    vPixelWidth := vBitmap.Width;
    vPixelHeight := vBitmap.Height;
  finally
    vBitmap.Free;
  end;
  if (vPixelWidth <= 0) or (vPixelHeight <= 0) then
    Exit;
  vStream := TFileStream.Create(dlgOpen.FileName, fmOpenRead or
    fmShareDenyWrite);
  try
    SetLength(vBytes, vStream.Size);
    if Length(vBytes) > 0 then
      vStream.ReadBuffer(vBytes[0], Length(vBytes));
  finally
    vStream.Free;
  end;
  vMime := LowerCase(ExtractFileExt(dlgOpen.FileName));
  if vMime = '.bmp' then
    vMime := 'image/bmp'
  else if (vMime = '.jpg') or (vMime = '.jpeg') then
    vMime := 'image/jpeg'
  else if vMime = '.gif' then
    vMime := 'image/gif'
  else
    vMime := 'image/png';
  // the image goes to the image pool of the document, the command inserts
  // it at the caret (one undo step); 96 DPI pixels become points
  vParam := DoParam;
  vParam.Int1 := RichEdit.Document.Images.Add(vMime, vBytes, vPixelWidth,
    vPixelHeight);
  vParam.Value := vPixelWidth * 0.75;
  vParam.Value2 := vPixelHeight * 0.75;
  if vParam.Value > CS_IMAGE_MAX_WIDTH then
  begin
    vParam.Value2 := vParam.Value2 * CS_IMAGE_MAX_WIDTH / vParam.Value;
    vParam.Value := CS_IMAGE_MAX_WIDTH;
  end;
  vParam.Text := ExtractFileName(dlgOpen.FileName);
  if RichEdit.ExecuteCommand(recInsertImage, vParam) then
    DoSetMessage('Image ' + vParam.Text + ' inserted');
end;

procedure TFormMain.DoInsertLink;
var
  vParam: TsgcRichCommandParam;
begin
  // the URL comes from the edit box of the Links group; with a selection
  // the selected text becomes the link, else the URL is inserted
  vParam := DoParam;
  vParam.Text := Trim(DoItem('LinkURL').Text);
  if vParam.Text = '' then
    Exit;
  if RichEdit.ExecuteCommand(recInsertLink, vParam) then
    DoSetMessage('Link to ' + vParam.Text);
end;

procedure TFormMain.DoSetZoom(aZoom: Double);
begin
  RichEdit.Zoom := EnsureRange(aZoom, 0.5, 4);
  DoUpdateZoom;
end;

{ ... truncated, see the full demo at RichEdit/Delphi/EditorFMX/frmMain.pas }
```

