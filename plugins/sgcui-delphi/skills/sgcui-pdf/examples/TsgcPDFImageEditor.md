# TsgcPDFImageEditor - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/ImageEditor** demo: the interface `uses` clause, the `TsgcPDFImageEditor` instance declarations and the routines that use them.

API reference: [TsgcPDFImageEditor](../reference/api/TsgcPDFImageEditor.md)
Source demo: `PDF/Delphi/ImageEditor` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, Types, SysUtils, Classes, Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, Buttons,
  // sgc
  sgcPDF_ImageEditor, sgcPDF_ImageEditor_VCL;

    FEditor: TsgcPDFImageEditor;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // the control is created in code: the panels of the dfm take the top and
  // the bottom, the editor fills the rest
  FEditor := TsgcPDFImageEditor.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := alClient;
  FEditor.PenColor := clRed;
  FEditor.PenWidth := 3;
  FEditor.TextFont.Name := 'Segoe UI';
  FEditor.TextFont.Size := 16;
  FEditor.OnChange := DoEditorChange;
  FEditor.OnZoomChange := DoEditorChange;
  FEditor.OnSelectionChange := DoEditorChange;
  FEditor.OnToolChange := DoEditorToolChange;

  // BMP and JPEG on every version, PNG from Delphi 2009
{$IFDEF UNICODE}
  dlgOpen.Filter :=
    'Images (*.png;*.jpg;*.jpeg;*.bmp)|*.png;*.jpg;*.jpeg;*.bmp|' +
    'All files (*.*)|*.*';
{$ELSE}
  dlgOpen.Filter := 'Images (*.jpg;*.jpeg;*.bmp)|*.jpg;*.jpeg;*.bmp|' +
    'All files (*.*)|*.*';
{$ENDIF}
  cbColor.ItemIndex := 0;
  cbWidth.ItemIndex := 2;
  DoLoadSample;
  DoEditorToolChange(FEditor);
  ActiveControl := FEditor;
end;

procedure TFormMain.DoLoadSample;
var
  oBitmap: TBitmap;
  i: Integer;
begin
  // a small landscape drawn in code, so the demo needs no file
  oBitmap := TBitmap.Create;
  try
    oBitmap.PixelFormat := pf24bit;
    oBitmap.Width := 640;
    oBitmap.Height := 400;
    with oBitmap.Canvas do
    begin
      for i := 0 to 299 do
      begin
        Pen.Color := RGB(60 + i div 3, 120 + i div 4, 210 + i div 10);
        MoveTo(0, i);
        LineTo(640, i);
      end;
      Pen.Color := RGB(250, 200, 50);
      Brush.Color := RGB(255, 215, 70);
      Ellipse(470, 50, 570, 150);
      Pen.Color := RGB(50, 130, 60);
      Brush.Color := RGB(60, 145, 70);
      Polygon([Point(0, 260), Point(160, 190), Point(330, 250),
        Point(500, 180), Point(640, 240), Point(640, 400), Point(0, 400)]);
      Pen.Color := RGB(35, 100, 50);
      Brush.Color := RGB(40, 115, 55);
      Polygon([Point(0, 330), Point(220, 290), Point(420, 330),
        Point(640, 300), Point(640, 400), Point(0, 400)]);
      Brush.Style := bsClear;
      Font.Name := 'Segoe UI';
      Font.Size := 26;
      Font.Style := [fsBold];
      Font.Color := clWhite;
      TextOut(24, 20, 'sgcPDF image editor');
    end;
    FEditor.Assign(oBitmap);
  finally
    oBitmap.Free;
  end;
  FImageName := 'sample image';
  DoUpdateStatus;
end;

procedure TFormMain.DoEditorToolChange(Sender: TObject);
begin
  // the tool can change from the control too (Esc, a finished crop)
  DoToolButton(FEditor.Tool).Down := True;
  DoUpdateStatus;
end;

procedure TFormMain.DoUpdateStatus;
var
  vEdit: Boolean;
begin
  vEdit := not FEditor.ReadOnly;
  btnUndo.Enabled := vEdit and FEditor.CanUndo;
  btnRedo.Enabled := vEdit and FEditor.CanRedo;
  btnApplyCrop.Enabled := vEdit and (FEditor.Tool = itCrop);
  lblStatus.Caption := Format('Zoom: %d%%    Image: %d x %d (%s)    ' +
    'Result: %d x %d    Annotations: %d    Tool: %s',
    [Round(FEditor.Zoom * 100), FEditor.Model.ImageWidth,
    FEditor.Model.ImageHeight, FImageName, FEditor.Model.OutputWidth,
    FEditor.Model.OutputHeight, FEditor.Model.Annotations.Count,
    CS_TOOLS[FEditor.Tool]]);
end;

procedure TFormMain.btnOpenClick(Sender: TObject);
begin
  if dlgOpen.Execute then
  begin
    FEditor.LoadFromFile(dlgOpen.FileName);
    FImageName := ExtractFileName(dlgOpen.FileName);
    DoUpdateStatus;
  end;
end;

procedure TFormMain.btnSaveClick(Sender: TObject);
begin
  // the format comes from the extension: .jpg, .bmp, PNG otherwise
  if dlgSave.Execute then
    FEditor.SaveToFile(dlgSave.FileName);
end;

procedure TFormMain.btnExportPDFClick(Sender: TObject);
begin
  // one page at the size of the result, the annotations as PDF vectors
  if dlgExport.Execute then
    FEditor.ExportToPDF(dlgExport.FileName);
end;

procedure TFormMain.btnUndoClick(Sender: TObject);
begin
  FEditor.Undo;
end;

procedure TFormMain.btnRedoClick(Sender: TObject);
begin
  FEditor.Redo;
end;

procedure TFormMain.btnRotateLeftClick(Sender: TObject);
begin
  FEditor.RotateLeft;
end;

procedure TFormMain.btnRotateRightClick(Sender: TObject);
begin
  FEditor.RotateRight;
end;

procedure TFormMain.btnFlipHClick(Sender: TObject);
begin
  FEditor.FlipH;
end;

procedure TFormMain.btnFlipVClick(Sender: TObject);
begin
  FEditor.FlipV;
end;

procedure TFormMain.btnApplyCropClick(Sender: TObject);
begin
  FEditor.ApplyCrop;
end;

procedure TFormMain.btnFitPageClick(Sender: TObject);
begin
  FEditor.ZoomMode := izmFitPage;
end;

procedure TFormMain.btnFitWidthClick(Sender: TObject);
begin
  FEditor.ZoomMode := izmFitWidth;
end;

procedure TFormMain.btnActualSizeClick(Sender: TObject);
begin
  FEditor.ZoomMode := izmActualSize;
end;

procedure TFormMain.btnZoomInClick(Sender: TObject);
begin
  FEditor.ZoomIn;
end;

procedure TFormMain.btnZoomOutClick(Sender: TObject);
begin
  FEditor.ZoomOut;
end;

procedure TFormMain.btnToolClick(Sender: TObject);
begin
  // the Tag of every tool button is the ordinal of its TsgcPDFImageTool
  FEditor.Tool := TsgcPDFImageTool(TSpeedButton(Sender).Tag);
end;

procedure TFormMain.cbColorChange(Sender: TObject);
begin
  // new annotations and the selected ones take the colour
  if cbColor.ItemIndex >= 0 then
    FEditor.PenColor := CS_COLORS[cbColor.ItemIndex];
end;

procedure TFormMain.cbWidthChange(Sender: TObject);
begin
  FEditor.PenWidth := StrToIntDef(cbWidth.Text, 3);
end;

procedure TFormMain.chkReadOnlyClick(Sender: TObject);
var
  i: Integer;
begin
  // a viewer: zoom and pan only, the editing commands are disabled
  FEditor.ReadOnly := chkReadOnly.Checked;
  if FEditor.ReadOnly and (FEditor.Tool <> itPan) then
    FEditor.Tool := itPan;
  for i := 0 to pnlTools.ControlCount - 1 do
    if (pnlTools.Controls[i] is TSpeedButton) and
      (pnlTools.Controls[i] <> btnPan) then
      pnlTools.Controls[i].Enabled := not FEditor.ReadOnly;
  btnRotateLeft.Enabled := not FEditor.ReadOnly;
  btnRotateRight.Enabled := not FEditor.ReadOnly;
  btnFlipH.Enabled := not FEditor.ReadOnly;
  btnFlipV.Enabled := not FEditor.ReadOnly;
  cbColor.Enabled := not FEditor.ReadOnly;
  cbWidth.Enabled := not FEditor.ReadOnly;
  DoUpdateStatus;
end;

```

