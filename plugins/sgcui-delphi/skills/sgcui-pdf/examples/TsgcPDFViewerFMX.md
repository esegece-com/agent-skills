# TsgcPDFViewerFMX - Example

Extracted from `frmMainFMX.pas` in the **PDF/Delphi/PDFViewerFMX** demo: the interface `uses` clause, the `TsgcPDFViewerFMX` instance declarations and the routines that use them.

API reference: [TsgcPDFViewerFMX](../reference/api/TsgcPDFViewerFMX.md)
Source demo: `PDF/Delphi/PDFViewerFMX` (file `frmMainFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Controls.Presentation, FMX.ListBox, FMX.Edit,
  sgcPDF_Types, sgcPDF_Annotations, sgcPDF_ViewerFMX, PDFSamplesFMX;

    FViewer: TsgcPDFViewerFMX;

procedure TformMainFMX.FormCreate(Sender: TObject);
var
  vI: Integer;
begin
  FViewer := TsgcPDFViewerFMX.Create(Self);
  FViewer.Parent := Self;
  FViewer.Align := TAlignLayout.Client;
  FViewer.OnPageChange := DoViewerChange;
  FViewer.OnZoomChange := DoViewerChange;
  FViewer.OnLinkClick := DoLinkClick;
  FViewer.OnMarqueeZoom := DoMarqueeZoom;
  // interactive annotations: the tools of the "Tool" combo box add new ones,
  // "Edit annotations" selects, moves, resizes and deletes them
  FViewer.AnnotationAuthor := edtAuthor.Text;
  FViewer.OnAnnotationSelect := DoAnnotationSelect;
  FViewer.OnAnnotationAdd := DoAnnotationAdd;
  FViewer.OnAnnotationChange := DoAnnotationChange;
  FViewer.OnAnnotationDelete := DoAnnotationDelete;
  // the items follow the order of TsgcPDFViewerAnnotationTool
  cboTool.Items.CommaText := '"Select / move",Note,"Free text",Highlight,' +
    'Underline,Strike-out,Line,Arrow,Square,Circle,Ink,Stamp';
  cboTool.ItemIndex := 0;
  // prepress inspection: cursor position and measurements in MeasureUnit;
  // the items follow the order of TsgcPDFPageBox and TsgcPDFMeasureUnit
  FViewer.OnPageMouseMove := DoPageMouseMove;
  FViewer.OnMeasure := DoMeasure;
  FCursorPage := -1;
  FMeasureDistance := -1;
  cboPageBox.Items.CommaText := 'MediaBox,CropBox,BleedBox,TrimBox,ArtBox';
  cboPageBox.ItemIndex := Ord(FViewer.PageBox);
  cboMeasureUnit.Items.CommaText := 'pt,mm,cm,in';
  cboMeasureUnit.ItemIndex := Ord(FViewer.MeasureUnit);

  // the annotations as a comment list, grouped by page, with their replies;
  // a click selects the annotation in the viewer
  FComments := TsgcPDFCommentsViewFMX.Create(Self);
  FComments.Parent := pnlComments;
  FComments.Align := TAlignLayout.Client;
  FComments.GroupByPage := True;
  FComments.ShowReplies := True;
  FComments.Viewer := FViewer;

  // sample selector: the built-in sample, then the sample files
  cboSamples.Items.Add('Built-in sample');
  for vI := 0 to CS_SAMPLE_COUNT - 1 do
    cboSamples.Items.Add(SampleCaption(vI));
  cboSamples.ItemIndex := 0;
  // the first run writes the sample files (a few seconds), later runs reuse
  // them; --test uses its own temporary folder
  if not FindCmdLineSwitch('-test', ['-'], True) then
  begin
    FSamplesFolder := SamplesFolder;
    EnsureSamples(FSamplesFolder);
  end;
{$IF defined(IOS) or defined(ANDROID)}
  // no file dialog on mobile: the built-in sample is shown, the combo opens
  // the sample files
  btnOpen.Visible := False;
  LoadBuiltInSample;
{$ELSE}
  if (ParamCount > 0) and FileExists(ParamStr(1)) then
    OpenFile(ParamStr(1))
  else
    LoadBuiltInSample;
{$ENDIF}
  UpdateStatus;
end;

procedure TformMainFMX.LoadBuiltInSample;
var
  vStream: TBytesStream;
begin
  vStream := TBytesStream.Create(SamplePDF);
  try
    FViewer.LoadFromStream(vStream);
  finally
    vStream.Free;
  end;
  DocumentLoaded('');
end;

function TformMainFMX.RunSelfTest: Integer;
var
  vFolder, vFileName, vResult: string;
  vI: Integer;
begin
  Result := 0;
  vResult := '';
  vFolder := TPath.Combine(TPath.GetTempPath, 'sgcPDF_ViewerFMX_test_' +
    FormatDateTime('hhnnsszzz', Now));
  try
    ForceDirectories(vFolder);
    FSamplesFolder := vFolder;
    if EnsureSamples(vFolder) <> CS_SAMPLE_COUNT then
      raise Exception.Create('samples not written');
    for vI := 0 to CS_SAMPLE_COUNT - 1 do
    begin
      cboSamples.ItemIndex := vI + 1;
      vFileName := TPath.Combine(vFolder, SampleName(vI));
      if FFileName <> vFileName then
        OpenFile(vFileName);
      vResult := vResult + Format(' %s=%d pages %d KB', [SampleCaption(vI),
        FViewer.PageCount, TFile.GetSize(vFileName) div 1024]);
      if FViewer.PageCount <> SamplePageCount(vI) then
        Result := 1;
    end;
  except
    on E: Exception do
    begin
      vResult := vResult + ' error: ' + E.Message;
      Result := 1;
    end;
  end;
  if Result = 0 then
    vResult := 'SELFTEST OK' + vResult
  else
    vResult := 'SELFTEST FAILED' + vResult;
  TFile.WriteAllText(TPath.Combine(vFolder, 'selftest.txt'), vResult);
end;

procedure TformMainFMX.OpenFile(const AFileName: string);
begin
  FViewer.LoadFromFile(AFileName);
  DocumentLoaded(AFileName);
end;

procedure TformMainFMX.cboPageBoxChange(Sender: TObject);
begin
  // the box shown as the page: a box the page does not define falls back to
  // the CropBox, the CropBox to the MediaBox; the pages are laid out again
  if (FViewer <> nil) and (cboPageBox.ItemIndex >= 0) then
    FViewer.PageBox := TsgcPDFPageBox(cboPageBox.ItemIndex);
end;

procedure TformMainFMX.chkShowBoxChange(Sender: TObject);
var
  vBoxes: TsgcPDFPageBoxes;
begin
  // outlines of the boxes over the pages, drawn with MediaBoxColor,
  // CropBoxColor, BleedBoxColor, TrimBoxColor and ArtBoxColor
  vBoxes := [];
  if chkMediaBox.IsChecked then
    Include(vBoxes, ppbMediaBox);
  if chkCropBox.IsChecked then
    Include(vBoxes, ppbCropBox);
  if chkBleedBox.IsChecked then
    Include(vBoxes, ppbBleedBox);
  if chkTrimBox.IsChecked then
    Include(vBoxes, ppbTrimBox);
  if chkArtBox.IsChecked then
    Include(vBoxes, ppbArtBox);
  FViewer.ShowPageBoxes := vBoxes;
end;

procedure TformMainFMX.chkOverprintChange(Sender: TObject);
begin
  // simulates overprinting like the Overprint Preview of Acrobat
  FViewer.OverprintPreview := chkOverprint.IsChecked;
end;

procedure TformMainFMX.chkMeasureChange(Sender: TObject);
begin
  // a drag on a page measures a distance; switching it off removes the
  // measurement shown
  FViewer.MeasureMode := chkMeasure.IsChecked;
  if not chkMeasure.IsChecked then
  begin
    FViewer.ClearMeasure;
    FMeasureDistance := -1;
  end;
  UpdatePrepress;
end;

procedure TformMainFMX.cboMeasureUnitChange(Sender: TObject);
begin
  if (FViewer <> nil) and (cboMeasureUnit.ItemIndex >= 0) then
  begin
    FViewer.MeasureUnit := TsgcPDFMeasureUnit(cboMeasureUnit.ItemIndex);
    UpdatePrepress;
  end;
end;

procedure TformMainFMX.chkBoxHintsChange(Sender: TObject);
begin
  // the hint over a page lists the boxes under the cursor with their size
  FViewer.ShowPageBoxHints := chkBoxHints.IsChecked;
end;

procedure TformMainFMX.UpdatePrepress;
var
  vText: string;
begin
  if FCursorPage >= 0 then
    vText := Format('P%d  X %.2f  Y %.2f %s',
      [FCursorPage + 1, FViewer.PointsToUnit(FCursorX),
      FViewer.PointsToUnit(FCursorY), FViewer.MeasureUnitName])
  else
    vText := 'X -  Y -';
  if FMeasureDistance >= 0 then
    vText := vText + Format('   Measure %.2f %s',
      [FViewer.PointsToUnit(FMeasureDistance), FViewer.MeasureUnitName]);
  lblPrepress.Text := vText;
end;

procedure TformMainFMX.chkEditAnnotationsChange(Sender: TObject);
begin
  // the tools keep working without editing; editing adds the selection
  // (move, resize, Delete key, double click to open the popup note)
  FViewer.AnnotationEditing := chkEditAnnotations.IsChecked;
  if not chkEditAnnotations.IsChecked then
    btnDeleteAnnotation.Enabled := False;
end;

procedure TformMainFMX.cboToolChange(Sender: TObject);
begin
  // vatNone (select) to vatStamp; a text markup tool chosen while text is
  // selected marks that text at once
  if cboTool.ItemIndex >= 0 then
    FViewer.AnnotationTool := TsgcPDFViewerAnnotationTool(cboTool.ItemIndex);
end;

procedure TformMainFMX.edtAuthorChangeTracking(Sender: TObject);
begin
  // written as the author (/T) of the new annotations and replies
  FViewer.AnnotationAuthor := edtAuthor.Text;
end;

procedure TformMainFMX.btnDeleteAnnotationClick(Sender: TObject);
begin
  FViewer.DeleteSelectedAnnotation;
end;

{ ... truncated, see the full demo at PDF/Delphi/PDFViewerFMX/frmMainFMX.pas }
```

