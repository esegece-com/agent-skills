# TsgcPDFImageEditorFMX - Example

Extracted from `frmMain.pas` in the **PDF/FMX/ImageEditor** demo: the interface `uses` clause, the `TsgcPDFImageEditorFMX` instance declarations and the routines that use them.

API reference: [TsgcPDFImageEditorFMX](../reference/api/TsgcPDFImageEditorFMX.md)
Source demo: `PDF/FMX/ImageEditor` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Dialogs,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
{$IFDEF DXE8}
  System.Math.Vectors,
{$ENDIF}
  // sgc
  sgcPDF_ImageEditor, sgcPDF_ImageEditor_FMX;

    FEditor: TsgcPDFImageEditorFMX;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // the control is created in code: the layouts of the fmx take the top and
  // the bottom, the editor fills the rest
  FEditor := TsgcPDFImageEditorFMX.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := TAlignLayout.Client;
  FEditor.PenColor := TAlphaColors.Red;
  FEditor.PenWidth := 3;
  FEditor.TextSettings.Font.Family := 'Segoe UI';
  FEditor.TextSettings.Font.Size := 16;
  FEditor.OnChange := DoEditorChange;
  FEditor.OnZoomChange := DoEditorChange;
  FEditor.OnSelectionChange := DoEditorChange;
  FEditor.OnToolChange := DoEditorToolChange;

  cbColor.ItemIndex := 0;
  cbWidth.ItemIndex := 2;
  DoLoadSample;
  DoEditorToolChange(FEditor);
end;

procedure TFormMain.DoLoadSample;
var
  oBitmap: TBitmap;
  vPolygon: TPolygon;
  i: Integer;
begin
  // a small landscape drawn in code, so the demo needs no file
  oBitmap := TBitmap.Create(640, 400);
  try
    if oBitmap.Canvas.BeginScene then
      try
        oBitmap.Canvas.Fill.Kind := TBrushKind.Solid;
        for i := 0 to 299 do
        begin
          oBitmap.Canvas.Fill.Color := DoRGB(60 + i div 3, 120 + i div 4,
            210 + i div 10);
          oBitmap.Canvas.FillRect(RectF(0, i, 640, i + 1), 0, 0, [], 1);
        end;
        oBitmap.Canvas.Fill.Color := DoRGB(255, 215, 70);
        oBitmap.Canvas.FillEllipse(RectF(470, 50, 570, 150), 1);
        SetLength(vPolygon, 7);
        vPolygon[0] := PointF(0, 260);
        vPolygon[1] := PointF(160, 190);
        vPolygon[2] := PointF(330, 250);
        vPolygon[3] := PointF(500, 180);
        vPolygon[4] := PointF(640, 240);
        vPolygon[5] := PointF(640, 400);
        vPolygon[6] := PointF(0, 400);
        oBitmap.Canvas.Fill.Color := DoRGB(60, 145, 70);
        oBitmap.Canvas.FillPolygon(vPolygon, 1);
        SetLength(vPolygon, 6);
        vPolygon[0] := PointF(0, 330);
        vPolygon[1] := PointF(220, 290);
        vPolygon[2] := PointF(420, 330);
        vPolygon[3] := PointF(640, 300);
        vPolygon[4] := PointF(640, 400);
        vPolygon[5] := PointF(0, 400);
        oBitmap.Canvas.Fill.Color := DoRGB(40, 115, 55);
        oBitmap.Canvas.FillPolygon(vPolygon, 1);
        oBitmap.Canvas.Fill.Color := TAlphaColors.White;
        oBitmap.Canvas.Font.Family := 'Segoe UI';
        oBitmap.Canvas.Font.Size := 34;
        oBitmap.Canvas.Font.Style := [TFontStyle.fsBold];
        oBitmap.Canvas.FillText(RectF(24, 14, 620, 70), 'sgcPDF image editor',
          False, 1, [], TTextAlign.Leading, TTextAlign.Leading);
      finally
        oBitmap.Canvas.EndScene;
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
  DoToolButton(FEditor.Tool).IsPressed := True;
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
  lblStatus.Text := Format('Zoom: %d%%    Image: %d x %d (%s)    ' +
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
  if cbWidth.ItemIndex >= 0 then
    FEditor.PenWidth := StrToIntDef(cbWidth.Items[cbWidth.ItemIndex], 3);
end;

procedure TFormMain.chkReadOnlyChange(Sender: TObject);
var
  i: Integer;
begin
  // a viewer: zoom and pan only, the editing commands are disabled
  FEditor.ReadOnly := chkReadOnly.IsChecked;
  if FEditor.ReadOnly and (FEditor.Tool <> itPan) then
    FEditor.Tool := itPan;
  for i := 0 to lytTools.ChildrenCount - 1 do
    if (lytTools.Children[i] is TSpeedButton) and
      (lytTools.Children[i] <> btnPan) then
      TSpeedButton(lytTools.Children[i]).Enabled := not FEditor.ReadOnly;
  btnRotateLeft.Enabled := not FEditor.ReadOnly;
  btnRotateRight.Enabled := not FEditor.ReadOnly;
  btnFlipH.Enabled := not FEditor.ReadOnly;
  btnFlipV.Enabled := not FEditor.ReadOnly;
  cbColor.Enabled := not FEditor.ReadOnly;
  cbWidth.Enabled := not FEditor.ReadOnly;
  DoUpdateStatus;
end;

```

