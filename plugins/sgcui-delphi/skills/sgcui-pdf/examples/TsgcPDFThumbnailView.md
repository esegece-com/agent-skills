# TsgcPDFThumbnailView - Example

Extracted from `frmMain.pas` in the **PDF/Delphi/PDFViewerControl** demo: the interface `uses` clause, the `TsgcPDFThumbnailView` instance declarations and the routines that use them.

API reference: [TsgcPDFThumbnailView](../reference/api/TsgcPDFThumbnailView.md)
Source demo: `PDF/Delphi/PDFViewerControl` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes,
{$IF CompilerVersion >= 23}
  UITypes,
{$IFEND}
  Graphics, Controls, Forms, Dialogs,
  StdCtrls, ExtCtrls, ComCtrls, CheckLst,
  // sgc
  sgcPDF_Types, sgcPDF_Forms, sgcPDF_Annotations, sgcPDF_ViewerVCL;

    FThumbnails: TsgcPDFThumbnailView;

procedure TformMain.FormCreate(Sender: TObject);
begin
  FViewer := TsgcPDFViewerControl.Create(Self);
  FViewer.Parent := pnlViewer;
  FViewer.Align := alClient;
  FViewer.OnPageChange := DoPageChange;
  FViewer.OnZoomChange := DoZoomChange;
  FViewer.OnLinkClick := DoLinkClick;
  FViewer.FormFilling := True;
  FViewer.OnFieldChange := DoFieldChange;
  // interactive annotations: the tools of the "Tool" combo box add new ones,
  // "Edit annotations" selects, moves, resizes and deletes them
  FViewer.AnnotationAuthor := edtAuthor.Text;
  FViewer.OnAnnotationSelect := DoAnnotationSelect;
  FViewer.OnAnnotationAdd := DoAnnotationAdd;
  FViewer.OnAnnotationChange := DoAnnotationChange;
  FViewer.OnAnnotationDelete := DoAnnotationDelete;
  // prepress inspection: cursor position and measurements in MeasureUnit
  FViewer.OnPageMouseMove := DoPageMouseMove;
  FViewer.OnMeasure := DoMeasure;
  FCursorPage := -1;
  FMeasureDistance := -1;

  FThumbnails := TsgcPDFThumbnailView.Create(Self);
  FThumbnails.Parent := tabThumbnails;
  FThumbnails.Align := alClient;
  FThumbnails.Viewer := FViewer;

  FOutline := TsgcPDFOutlineView.Create(Self);
  FOutline.Parent := tabBookmarks;
  FOutline.Align := alClient;
  FOutline.Viewer := FViewer;

  // the annotations as a comment list, grouped by page, with their replies;
  // a click selects the annotation in the viewer
  FComments := TsgcPDFCommentsView.Create(Self);
  FComments.Parent := tabComments;
  FComments.Align := alClient;
  FComments.GroupByPage := True;
  FComments.ShowReplies := True;
  FComments.Viewer := FViewer;

  cboTool.ItemIndex := 0;
  // the items follow the order of TsgcPDFPageBox and TsgcPDFMeasureUnit
  cboPageBox.ItemIndex := Ord(FViewer.PageBox);
  cboMeasureUnit.ItemIndex := Ord(FViewer.MeasureUnit);
  cboZoomMode.ItemIndex := 1;
  cboViewMode.ItemIndex := 1;
  UpdateStatus;
  UpdateMatches;
  if (ParamCount > 0) and FileExists(ParamStr(1)) then
    OpenFile(ParamStr(1));
end;

```

