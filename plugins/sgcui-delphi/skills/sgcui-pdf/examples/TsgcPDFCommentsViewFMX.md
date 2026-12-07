# TsgcPDFCommentsViewFMX - Example

Extracted from `frmMainFMX.pas` in the **PDF/FMX/PDFViewer** demo: the interface `uses` clause, the `TsgcPDFCommentsViewFMX` instance declarations and the routines that use them.

API reference: [TsgcPDFCommentsViewFMX](../reference/api/TsgcPDFCommentsViewFMX.md)
Source demo: `PDF/FMX/PDFViewer` (file `frmMainFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Controls.Presentation, FMX.ListBox, FMX.Edit,
  FMX.TabControl,
  sgcPDF_Types, sgcPDF_Annotations, sgcPDF_ViewerFMX, PDFSamplesFMX;

    FComments: TsgcPDFCommentsViewFMX;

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
  // the items follow the order of TsgcPDFViewerFMXViewMode
  cboViewMode.Items.CommaText := '"Single page",Continuous,"Two page"';
  cboViewMode.ItemIndex := Ord(FViewer.ViewMode);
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

  // the pages as thumbnails, rendered when they become visible; a click goes
  // to the page and the current page of the viewer is selected
  FThumbnails := TsgcPDFThumbnailViewFMX.Create(Self);
  FThumbnails.Parent := tabThumbnails;
  FThumbnails.Align := TAlignLayout.Client;
  FThumbnails.Viewer := FViewer;

  // the bookmarks (outline) of the document as a tree, rebuilt when another
  // document is opened; a click goes to the bookmark destination
  FOutline := TsgcPDFOutlineViewFMX.Create(Self);
  FOutline.Parent := tabBookmarks;
  FOutline.Align := TAlignLayout.Client;
  FOutline.Viewer := FViewer;

  // the annotations as a comment list, grouped by page, with their replies;
  // a click selects the annotation in the viewer
  FComments := TsgcPDFCommentsViewFMX.Create(Self);
  FComments.Parent := tabComments;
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

```

