# TsgcPDFViewerControl

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFViewerControl** (unit sgcPDF_ViewerVCL) is a VCL control that shows PDF documents inside your forms. Drop it on a form, or create it at runtime, and load a file. Pages are rendered by TsgcPDFRendererGDI in the background into a bounded page cache, so large documents open quickly and scroll smoothly. It is on the **sgcPDF** palette page with the companion controls TsgcPDFThumbnailView, TsgcPDFOutlineView and TsgcPDFCommentsView.

Features: continuous or single page layout, zoom modes, keyboard, mouse wheel and hand tool navigation, text selection and copy, search with highlighting, link navigation, interactive form filling, annotation review and editing, and printing. High DPI aware on Delphi 10.3 and newer.

### Theme

With **UseUITheme** True the viewer takes its chrome colours from the sgcUI application theme: the area around the pages from Background, the annotation pop up and its replies from Surface and Text, the text selection from Selection, and the scroll bars turn dark under a dark theme. The thumbnail view, the outline view and the comments view have the same property for their pane, text, selection and tree colours. The colour properties keep their values and apply again when UseUITheme is False. The pages, the page boxes, the search highlights and the annotation colours are content and do not change. The controls repaint when the application theme, the preset or the accent changes. See Application Theme.

The connection to the theme is the unit sgcUIPDF_Theme of the sgcUIPDF package: add it to the uses of one unit of the application (C++Builder: #pragma link "sgcUIPDF_Theme"). Without it, UseUITheme changes nothing.

```pascal
uses
  Classes, Controls,
  sgcPDF_ViewerVCL, sgcUIPDF_Theme;

procedure ThemeViewer(aViewer: TsgcPDFViewerControl;
  aThumbnails: TsgcPDFThumbnailView);
begin
  // sgcUIPDF_Theme in the uses connects the viewers to the sgcUI theme;
  // the page content keeps its own colours
  aViewer.UseUITheme := True;
  aThumbnails.UseUITheme := True;
end;
```

```cpp
#include "sgcPDF_ViewerVCL.hpp"
#include "sgcUIPDF_Theme.hpp"
#pragma link "sgcUIPDF_Theme"

void ThemeViewer(TsgcPDFViewerControl *aViewer, TsgcPDFThumbnailView *aThumbnails)
{
  // sgcUIPDF_Theme connects the viewers to the sgcUI theme;
  // the page content keeps its own colours
  aViewer->UseUITheme = true;
  aThumbnails->UseUITheme = true;
}
```

### Mouse and Keyboard

- Mouse wheel scrolls, Ctrl + wheel zooms.
- Arrow keys, Page Up, Page Down, Space, Home and End scroll and change pages.
- Ctrl+A selects all the text of the document, Ctrl+C and Ctrl+Insert copy the selection.
- Tab moves between form fields while form filling.
- A click on an annotation with contents or replies opens its popup. While AnnotationEditing is True, a click selects an annotation, a drag moves it, the handles resize it, Delete removes it and the arrow keys move it (10 points with Shift).
- Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the annotation popup, clears the selection and cancels the annotation tool.
- OnPageMouseDown fires before the viewer handles a press. Set AHandled to True to handle the press yourself, and the viewer skips selection, panning, tools, links and annotations until the button is released. OnMouseMove fires after the viewer has set its own cursor, so a handler can change Cursor, for example to crSizeAll over an object drawn in OnPaintPage.

### Example: Viewer with Thumbnails and Bookmarks

```pascal
constructor TMainForm.CreateViewer(AOwner: TComponent);
begin
  CreateNew(AOwner);
  Width := 1100;
  Height := 800;
  // page thumbnails on the left
  FThumbnails := TsgcPDFThumbnailView.Create(Self);
  FThumbnails.Parent := Self;
  FThumbnails.Align := alLeft;
  FThumbnails.Width := 160;
  FThumbnails.ThumbnailWidth := 120;
  // bookmarks (outline) tree on the right
  FOutline := TsgcPDFOutlineView.Create(Self);
  FOutline.Parent := Self;
  FOutline.Align := alRight;
  FOutline.Width := 220;
  // the viewer fills the rest of the form
  FViewer := TsgcPDFViewerControl.Create(Self);
  FViewer.Parent := Self;
  FViewer.Align := alClient;
  FViewer.ZoomMode := zmFitWidth;
  FViewer.ViewMode := pvmContinuous;
  FViewer.OnPageChange := OnPageChangeEvent;
  FViewer.OnLinkClick := OnLinkClickEvent;
  FViewer.OnFieldChange := OnFieldChangeEvent;
  FViewer.OnSearchProgress := OnSearchProgressEvent;
  // link the side panels to the viewer
  FThumbnails.Viewer := FViewer;
  FOutline.Viewer := FViewer;
  FViewer.LoadFromFile('sample.pdf');
end;
```

```cpp
__fastcall TMainForm::TMainForm(TComponent *AOwner)
  : TForm(AOwner, 0) // CreateNew
{
  Width = 1100;
  Height = 800;
  // page thumbnails on the left
  FThumbnails = new TsgcPDFThumbnailView(this);
  FThumbnails->Parent = this;
  FThumbnails->Align = alLeft;
  FThumbnails->Width = 160;
  FThumbnails->ThumbnailWidth = 120;
  // bookmarks (outline) tree on the right
  FOutline = new TsgcPDFOutlineView(this);
  FOutline->Parent = this;
  FOutline->Align = alRight;
  FOutline->Width = 220;
  // the viewer fills the rest of the form
  FViewer = new TsgcPDFViewerControl(this);
  FViewer->Parent = this;
  FViewer->Align = alClient;
  FViewer->ZoomMode = zmFitWidth;
  FViewer->ViewMode = pvmContinuous;
  FViewer->OnPageChange = OnPageChangeEvent;
  FViewer->OnLinkClick = OnLinkClickEvent;
  FViewer->OnFieldChange = OnFieldChangeEvent;
  FViewer->OnSearchProgress = OnSearchProgressEvent;
  // link the side panels to the viewer
  FThumbnails->Viewer = FViewer;
  FOutline->Viewer = FViewer;
  FViewer->LoadFromFile("sample.pdf");
}
```

### Example: Events

```pascal
procedure TMainForm.OnPageChangeEvent(Sender: TObject);
begin
  Caption := Format('Page %d of %d, zoom %.0f%%',
    [FViewer.PageIndex + 1, FViewer.PageCount, FViewer.Zoom]);
end;

procedure TMainForm.OnLinkClickEvent(Sender: TObject; APageIndex: Integer;
  const AURI: string; var AHandled: Boolean);
begin
  // AURI is empty for links to a page of the same document
  if AURI <> '' then
    AHandled := MessageDlg('Open ' + AURI + '?', mtConfirmation,
      [mbYes, mbNo], 0) <> mrYes;
end;

procedure TMainForm.OnFieldChangeEvent(Sender: TObject;
  AField: TsgcPDFFormField);
begin
  // a form field was edited in the viewer: save the filled form
  FViewer.Document.SaveToFile('filled.pdf');
end;

procedure TMainForm.OnSearchProgressEvent(Sender: TObject;
  APageIndex, APageCount: Integer; var ACancel: Boolean);
begin
  Caption := Format('Searching page %d of %d', [APageIndex + 1, APageCount]);
end;
```

```cpp
void __fastcall TMainForm::OnPageChangeEvent(TObject *Sender)
{
  Caption = Format("Page %d of %d, zoom %.0f%%",
    ARRAYOFCONST((FViewer->PageIndex + 1, FViewer->PageCount, (Extended)FViewer->Zoom)));
}

void __fastcall TMainForm::OnLinkClickEvent(TObject *Sender, int APageIndex,
  const String AURI, bool &AHandled)
{
  // AURI is empty for links to a page of the same document
  if (AURI != "")
    AHandled = MessageDlg("Open " + AURI + "?", mtConfirmation,
      TMsgDlgButtons() << mbYes << mbNo, 0) != mrYes;
}

void __fastcall TMainForm::OnFieldChangeEvent(TObject *Sender,
  TsgcPDFFormField *AField)
{
  // a form field was edited in the viewer: save the filled form
  FViewer->Document->SaveToFile("filled.pdf");
}

void __fastcall TMainForm::OnSearchProgressEvent(TObject *Sender,
  int APageIndex, int APageCount, bool &ACancel)
{
  Caption = Format("Searching page %d of %d", ARRAYOFCONST((APageIndex + 1, APageCount)));
}
```

### Example: Search and Copy

```pascal
procedure TMainForm.SearchAndCopy;
begin
  // every match of the document is highlighted, the first one is shown
  if FViewer.FindText('invoice', False, True) then
  begin
    ShowMessage(Format('%d matches', [FViewer.SearchResults]));
    FViewer.FindNext;
  end;
  // select the text of the current page and copy it to the clipboard
  FViewer.SelectPage(FViewer.PageIndex);
  if FViewer.HasSelection then
    FViewer.CopyToClipboard;
end;
```

```cpp
void __fastcall TMainForm::SearchAndCopy()
{
  // every match of the document is highlighted, the first one is shown
  if (FViewer->FindText("invoice", false, true))
  {
    ShowMessage(Format("%d matches", ARRAYOFCONST((FViewer->SearchResults))));
    FViewer->FindNext();
  }
  // select the text of the current page and copy it to the clipboard
  FViewer->SelectPage(FViewer->PageIndex);
  if (FViewer->HasSelection)
    FViewer->CopyToClipboard();
}
```

### Example: Printing

```pascal
procedure TMainForm.PrintPages;
begin
  // pages 1 to 3 (zero based indexes) on the default printer
  FViewer.Print(0, 2, 'My document');
end;
```

```cpp
void __fastcall TMainForm::PrintPages()
{
  // pages 1 to 3 (zero based indexes) on the default printer
  FViewer->Print(0, 2, "My document");
}
```

### Example: Print Dialog and Print Preview

```pascal
procedure TMainForm.btnPrintClick(Sender: TObject);
begin
  // printer, page range, copies and collate; False when cancelled
  FViewer.PrintDialog('My document');
end;
```

```cpp
void __fastcall TMainForm::btnPrintClick(TObject *Sender)
{
  // printer, page range, copies and collate; false when cancelled
  FViewer->PrintDialog("My document");
}
```

### Annotations

The viewer draws the annotations of `Document.Annotations`. Clicking an annotation that has contents or replies opens a popup with its author, date, contents and replies. Handle OnAnnotationClick, or set ShowAnnotationPopups to False, to show your own user interface instead.

With **AnnotationEditing** set to True the user can also change the annotations:

- A click selects an annotation and shows its handles. Drag the annotation to move it, or drag a handle to resize it.
- Delete removes the selected annotation with its replies. OnAnnotationDelete can refuse it.
- The arrow keys move the selected annotation by 1 point, or by 10 points with Shift.
- The text of the popup can be edited, and its Reply box adds a reply written by AnnotationAuthor.
- Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the popup, clears the selection and cancels the current tool.

Set **AnnotationTool** to place one new annotation: click on a page, or drag over it, and the annotation is created with AnnotationAuthor and AnnotationColor. OnAnnotationAdd is fired and the tool goes back to vatNone.

| Tool | Annotation placed |
| --- | --- |
| vatNone | No tool (default). Clicks select annotations. |
| vatNote | Sticky note (TsgcPDFTextAnnotation). |
| vatFreeText | Text box (TsgcPDFFreeTextAnnotation). |
| vatHighlight, vatUnderline, vatStrikeOut | Text markup (TsgcPDFHighlightAnnotation) over the text you select with the mouse. |
| vatLine, vatArrow | Line, or line with an arrow at its end (TsgcPDFLineAnnotation). |
| vatSquare, vatCircle | Rectangle or ellipse (TsgcPDFShapeAnnotation). |
| vatInk | Freehand drawing (TsgcPDFInkAnnotation). |
| vatStamp | Stamp named AnnotationStampName (TsgcPDFStampAnnotation). |

Saving stays the job of the application. The viewer only changes the document in memory, and `Document.Annotations.Modified` tells whether there is anything to save. Call `Document.SaveIncremental` to append the changes and keep existing signatures valid, or `Document.SaveToFile` for a full save. See Annotations. After changing `Document.Annotations` in code, call AnnotationsChanged. To show the annotations as a list of comments next to the viewer, link a TsgcPDFCommentsView to it.

### Example: Annotations

```pascal
procedure TMainForm.SetupAnnotations;
begin
  FViewer.AnnotationEditing := True;
  FViewer.AnnotationAuthor := 'Reviewer';
  // clDefault (the default) uses the usual colour of each tool
  FViewer.AnnotationColor := clRed;
  FViewer.AnnotationStampName := 'Draft';
  FViewer.OnAnnotationSelect := OnAnnotationSelectEvent;
  FViewer.OnAnnotationAdd := OnAnnotationAddEvent;
  FViewer.OnAnnotationChange := OnAnnotationChangeEvent;
  FViewer.OnAnnotationDelete := OnAnnotationDeleteEvent;
  FViewer.OnAnnotationClick := OnAnnotationClickEvent;
end;

procedure TMainForm.NoteButtonClick(Sender: TObject);
begin
  // the next click on a page places a sticky note
  FViewer.AnnotationTool := vatNote;
end;

procedure TMainForm.DeleteButtonClick(Sender: TObject);
begin
  FViewer.DeleteSelectedAnnotation;
end;

procedure TMainForm.SaveButtonClick(Sender: TObject);
begin
  if FViewer.Document.Annotations.Modified then
    // the original bytes are kept, and so are the signatures of the file
    FViewer.Document.SaveIncremental(ChangeFileExt(FViewer.FileName, '') +
      '_reviewed.pdf');
end;

procedure TMainForm.OnAnnotationSelectEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation);
begin
  // AAnnotation is nil when the selection is cleared
  DeleteButton.Enabled := AAnnotation <> nil;
end;

procedure TMainForm.OnAnnotationAddEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation);
begin
  StatusBar.SimpleText := Format('%s added on page %d',
    [AAnnotation.ClassName, AAnnotation.PageIndex + 1]);
end;

procedure TMainForm.OnAnnotationChangeEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation);
begin
  StatusBar.SimpleText := 'Changed: ' + AAnnotation.Contents;
end;

procedure TMainForm.OnAnnotationDeleteEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation; var AAllow: Boolean);
begin
  AAllow := MessageDlg('Delete this annotation and its replies?',
    mtConfirmation, [mbYes, mbNo], 0) = mrYes;
end;

procedure TMainForm.OnAnnotationClickEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation; var AHandled: Boolean);
begin
  // no popup for stamps in this application
  AHandled := AAnnotation is TsgcPDFStampAnnotation;
end;
```

```cpp
void __fastcall TMainForm::SetupAnnotations()
{
  FViewer->AnnotationEditing = true;
  FViewer->AnnotationAuthor = "Reviewer";
  // clDefault (the default) uses the usual colour of each tool
  FViewer->AnnotationColor = clRed;
  FViewer->AnnotationStampName = "Draft";
  FViewer->OnAnnotationSelect = OnAnnotationSelectEvent;
  FViewer->OnAnnotationAdd = OnAnnotationAddEvent;
  FViewer->OnAnnotationChange = OnAnnotationChangeEvent;
  FViewer->OnAnnotationDelete = OnAnnotationDeleteEvent;
  FViewer->OnAnnotationClick = OnAnnotationClickEvent;
}

void __fastcall TMainForm::NoteButtonClick(TObject *Sender)
{
  // the next click on a page places a sticky note
  FViewer->AnnotationTool = vatNote;
}

void __fastcall TMainForm::DeleteButtonClick(TObject *Sender)
{
  FViewer->DeleteSelectedAnnotation();
}

void __fastcall TMainForm::SaveButtonClick(TObject *Sender)
{
  if (FViewer->Document->Annotations->Modified)
    // the original bytes are kept, and so are the signatures of the file
    FViewer->Document->SaveIncremental(ChangeFileExt(FViewer->FileName, "") + "_reviewed.pdf");
}

void __fastcall TMainForm::OnAnnotationSelectEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation)
{
  // AAnnotation is NULL when the selection is cleared
  DeleteButton->Enabled = AAnnotation != NULL;
}

void __fastcall TMainForm::OnAnnotationAddEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation)
{
  StatusBar->SimpleText = Format("%s added on page %d",
    ARRAYOFCONST((String(AAnnotation->ClassName()), AAnnotation->PageIndex + 1)));
}

void __fastcall TMainForm::OnAnnotationChangeEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation)
{
  StatusBar->SimpleText = "Changed: " + String(AAnnotation->Contents);
}

void __fastcall TMainForm::OnAnnotationDeleteEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation,
  bool &AAllow)
{
  AAllow = MessageDlg("Delete this annotation and its replies?", mtConfirmation,
    TMsgDlgButtons() << mbYes << mbNo, 0) == mrYes;
}

void __fastcall TMainForm::OnAnnotationClickEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation,
  bool &AHandled)
{
  // no popup for stamps in this application
  AHandled = dynamic_cast<TsgcPDFStampAnnotation*>(AAnnotation) != NULL;
}
```

### Form Filling

With FormFilling True, clicking a text or choice field opens an editor over the field, and clicking a check box or radio button toggles it. Field values are written into the document (TsgcPDFDocument.AcroForm) and the page is repainted. Handle OnFieldChange to react, and save the document with `Document.SaveToFile` to keep the filled values.

### Custom Renderer

The viewer creates its page renderer from **RendererClass** (`class of TsgcPDFRendererGDI`). Assigning a class frees the current renderer, clears the page cache and repaints the viewer. The new renderer gets PageBox, OverprintPreview and the layer visibility applied again. Assign nil to restore TsgcPDFRendererGDI. The viewer calls the `RenderPage` overload that takes a TsgcPDFPage for every page it draws, so override that overload in your descendant. RendererClass is a public property and does not appear in the Object Inspector.

```pascal
type
  TMyRenderer = class(TsgcPDFRendererGDI)
  public
    procedure RenderPage(ADC: HDC; AParser: TsgcPDFParser; APage: TsgcPDFPage;
      ARenderWidth, ARenderHeight: Integer; AOffsetX: Integer = 0;
      AOffsetY: Integer = 0); overload; override;
  end;

procedure TMyRenderer.RenderPage(ADC: HDC; AParser: TsgcPDFParser;
  APage: TsgcPDFPage; ARenderWidth, ARenderHeight: Integer; AOffsetX,
  AOffsetY: Integer);
begin
  inherited;
  // draw something extra over the page
  TextOut(ADC, AOffsetX + 10, AOffsetY + 10, 'DRAFT', 5);
end;

// plug it into the viewer
FViewer.RendererClass := TMyRenderer;
```

```cpp
class TMyRenderer : public TsgcPDFRendererGDI
{
public:
  using TsgcPDFRendererGDI::RenderPage;
  virtual void __fastcall RenderPage(HDC ADC, TsgcPDFParser* AParser,
    TsgcPDFPage* APage, int ARenderWidth, int ARenderHeight,
    int AOffsetX = 0, int AOffsetY = 0);
};

void __fastcall TMyRenderer::RenderPage(HDC ADC, TsgcPDFParser* AParser,
  TsgcPDFPage* APage, int ARenderWidth, int ARenderHeight,
  int AOffsetX, int AOffsetY)
{
  TsgcPDFRendererGDI::RenderPage(ADC, AParser, APage, ARenderWidth,
    ARenderHeight, AOffsetX, AOffsetY);
  // draw something extra over the page
  TextOut(ADC, AOffsetX + 10, AOffsetY + 10, L"DRAFT", 5);
}

// plug it into the viewer
FViewer->RendererClass = __classid(TMyRenderer);
```

### Example: Signature Placement

Signature stamps are dragged from a list box onto a page, moved with the mouse, and their page and rectangle are passed to the signer. Each stamp keeps its page and position in PDF user space (points), so it follows zoom, scrolling and page rotation. OnPaintPage draws the stamps, and OnPageMouseDown takes over a press on a stamp to move it. A stamp added by code, for example at a fixed position on the last page, is just another entry that the user can then move. Set DragMode of the list box to dmAutomatic, set FMoving to -1 when the form is created, and assign the handlers to the viewer events. Add Math to the uses clause for Min and Max. Include <vector> and <algorithm> for std::vector, std::min and std::max.

```pascal
type
  TStamp = record
    Page: Integer;        // zero based, as in the viewer
    Left, Bottom: Double; // PDF points
    Caption: string;
  end;

const
  STAMP_W = 200; STAMP_H = 60; // stamp size in PDF points

// TMainForm private: FStamps: array of TStamp; FMoving: Integer; FGrabX, FGrabY: Double;

procedure TMainForm.ViewerDragOver(Sender, Source: TObject; X, Y: Integer;
  State: TDragState; var Accept: Boolean);
begin
  Accept := (Source = lstStamps) and (lstStamps.ItemIndex >= 0);
end;

procedure TMainForm.ViewerDragDrop(Sender, Source: TObject; X, Y: Integer);
var
  LPage: Integer;
  LX, LY: Double;
begin
  if not Viewer.DeviceToPage(X, Y, LPage, LX, LY) then
    Exit; // dropped between pages
  SetLength(FStamps, Length(FStamps) + 1);
  FStamps[High(FStamps)].Page := LPage;
  FStamps[High(FStamps)].Left := LX - STAMP_W / 2; // centred on the drop point
  FStamps[High(FStamps)].Bottom := LY - STAMP_H / 2;
  FStamps[High(FStamps)].Caption := lstStamps.Items[lstStamps.ItemIndex];
  Viewer.Invalidate;
end;

procedure TMainForm.ViewerPaintPage(Sender: TObject; ACanvas: TCanvas;
  APageIndex: Integer; const ARect: TRect);
var
  i: Integer;
  P1, P2: TPoint;
begin
  ACanvas.Pen.Color := clBlue;
  ACanvas.Brush.Style := bsClear;
  for i := 0 to High(FStamps) do
    if FStamps[i].Page = APageIndex then
    begin
      // map two opposite corners and normalise, the page can be rotated
      P1 := Viewer.PageToDevice(APageIndex, FStamps[i].Left, FStamps[i].Bottom);
      P2 := Viewer.PageToDevice(APageIndex, FStamps[i].Left + STAMP_W, FStamps[i].Bottom + STAMP_H);
      ACanvas.Rectangle(Min(P1.X, P2.X), Min(P1.Y, P2.Y), Max(P1.X, P2.X), Max(P1.Y, P2.Y));
      ACanvas.TextOut(Min(P1.X, P2.X) + 4, Min(P1.Y, P2.Y) + 4, FStamps[i].Caption);
    end;
end;

procedure TMainForm.ViewerPageMouseDown(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; APageIndex: Integer; X, Y: Double; var AHandled: Boolean);
var
  i: Integer;
begin
  for i := High(FStamps) downto 0 do // the last one added is on top
    if (Button = mbLeft) and (FStamps[i].Page = APageIndex) and
      (X >= FStamps[i].Left) and (X <= FStamps[i].Left + STAMP_W) and
      (Y >= FStamps[i].Bottom) and (Y <= FStamps[i].Bottom + STAMP_H) then
    begin
      FMoving := i;
      FGrabX := X - FStamps[i].Left; // keep the grab offset
      FGrabY := Y - FStamps[i].Bottom;
      AHandled := True; // no text selection or panning while moving
      Exit;
    end;
end;

procedure TMainForm.ViewerMouseMove(Sender: TObject; Shift: TShiftState; X, Y: Integer);
var
  LPage: Integer;
  LX, LY: Double;
begin
  if (FMoving >= 0) and Viewer.DeviceToPage(X, Y, LPage, LX, LY) then
  begin
    FStamps[FMoving].Page := LPage; // it can move to another page
    FStamps[FMoving].Left := LX - FGrabX;
    FStamps[FMoving].Bottom := LY - FGrabY;
    Viewer.Cursor := crSizeAll; // the viewer has already set its own cursor
    Viewer.Invalidate;
  end;
end;

procedure TMainForm.ViewerMouseUp(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; X, Y: Integer);
begin
  FMoving := -1;
end;

PAdESSigner.VisibleSignature.Enabled := True; // sgcSign TsgcPAdESSigner
PAdESSigner.VisibleSignature.Page := FStamps[0].Page + 1; // one based
PAdESSigner.VisibleSignature.Left := Round(FStamps[0].Left);
PAdESSigner.VisibleSignature.Bottom := Round(FStamps[0].Bottom);
PAdESSigner.VisibleSignature.Right := PAdESSigner.VisibleSignature.Left + STAMP_W;
PAdESSigner.VisibleSignature.Top := PAdESSigner.VisibleSignature.Bottom + STAMP_H;
PAdESSigner.SignPDFFile('contract.pdf', 'signed.pdf');
```

```cpp
struct TStamp
{
  int Page;            // zero based, as in the viewer
  double Left, Bottom; // PDF points
  String Caption;
};

const int STAMP_W = 200, STAMP_H = 60; // stamp size in PDF points

// TMainForm private: std::vector<TStamp> FStamps; int FMoving; double FGrabX, FGrabY;

void __fastcall TMainForm::ViewerDragOver(TObject *Sender, TObject *Source,
  int X, int Y, TDragState State, bool &Accept)
{
  Accept = (Source == lstStamps) && (lstStamps->ItemIndex >= 0);
}

void __fastcall TMainForm::ViewerDragDrop(TObject *Sender, TObject *Source, int X, int Y)
{
  int LPage;
  double LX, LY;
  if (!Viewer->DeviceToPage(X, Y, LPage, LX, LY))
    return; // dropped between pages
  TStamp LStamp;
  LStamp.Page = LPage;
  LStamp.Left = LX - STAMP_W / 2.0; // centred on the drop point
  LStamp.Bottom = LY - STAMP_H / 2.0;
  LStamp.Caption = lstStamps->Items->Strings[lstStamps->ItemIndex];
  FStamps.push_back(LStamp);
  Viewer->Invalidate();
}

void __fastcall TMainForm::ViewerPaintPage(TObject *Sender, TCanvas *ACanvas,
  int APageIndex, const TRect &ARect)
{
  ACanvas->Pen->Color = clBlue;
  ACanvas->Brush->Style = bsClear;
  for (size_t i = 0; i < FStamps.size(); i++)
    if (FStamps[i].Page == APageIndex)
    {
      // map two opposite corners and normalise, the page can be rotated
      TPoint P1 = Viewer->PageToDevice(APageIndex, FStamps[i].Left, FStamps[i].Bottom);
      TPoint P2 = Viewer->PageToDevice(APageIndex, FStamps[i].Left + STAMP_W,
        FStamps[i].Bottom + STAMP_H);
      ACanvas->Rectangle(std::min(P1.x, P2.x), std::min(P1.y, P2.y),
        std::max(P1.x, P2.x), std::max(P1.y, P2.y));
      ACanvas->TextOut(std::min(P1.x, P2.x) + 4, std::min(P1.y, P2.y) + 4, FStamps[i].Caption);
    }
}

void __fastcall TMainForm::ViewerPageMouseDown(TObject *Sender, TMouseButton Button,
  TShiftState Shift, int APageIndex, double X, double Y, bool &AHandled)
{
  for (int i = (int)FStamps.size() - 1; i >= 0; i--) // the last one added is on top
    if (Button == mbLeft && FStamps[i].Page == APageIndex &&
      X >= FStamps[i].Left && X <= FStamps[i].Left + STAMP_W &&
      Y >= FStamps[i].Bottom && Y <= FStamps[i].Bottom + STAMP_H)
    {
      FMoving = i;
      FGrabX = X - FStamps[i].Left; // keep the grab offset
      FGrabY = Y - FStamps[i].Bottom;
      AHandled = true; // no text selection or panning while moving
      return;
    }
}

void __fastcall TMainForm::ViewerMouseMove(TObject *Sender, TShiftState Shift, int X, int Y)
{
  int LPage;
  double LX, LY;
  if (FMoving >= 0 && Viewer->DeviceToPage(X, Y, LPage, LX, LY))
  {
    FStamps[FMoving].Page = LPage; // it can move to another page
    FStamps[FMoving].Left = LX - FGrabX;
    FStamps[FMoving].Bottom = LY - FGrabY;
    Viewer->Cursor = crSizeAll; // the viewer has already set its own cursor
    Viewer->Invalidate();
  }
}

void __fastcall TMainForm::ViewerMouseUp(TObject *Sender, TMouseButton Button,
  TShiftState Shift, int X, int Y)
{
  FMoving = -1;
}

PAdESSigner->VisibleSignature->Enabled = true; // sgcSign TsgcPAdESSigner
PAdESSigner->VisibleSignature->Page = FStamps[0].Page + 1; // one based
PAdESSigner->VisibleSignature->Left = (int)(FStamps[0].Left + 0.5);
PAdESSigner->VisibleSignature->Bottom = (int)(FStamps[0].Bottom + 0.5);
PAdESSigner->VisibleSignature->Right = PAdESSigner->VisibleSignature->Left + STAMP_W;
PAdESSigner->VisibleSignature->Top = PAdESSigner->VisibleSignature->Bottom + STAMP_H;
PAdESSigner->SignPDFFile("contract.pdf", "signed.pdf");
```

TsgcPAdESSigner (sgcSign) takes a one based Page, and Left, Bottom, Right and Top in PDF points, while the page index of the viewer is zero based. To sign a document with several stamps, sign once per stamp and pass the output of each signature as the input of the next. See the PDFSignaturePlacement demo (**Demos\PDF\Delphi\PDFSignaturePlacement**) for a complete application.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `Editor: TWinControl (read-only)` | `TWinControl` | `__property TWinControl * Editor /* read-only */;` |  |
| `SelectedText: WideString (read-only)` | `WideString` | `__property WideString SelectedText /* read-only */;` |  |
| `HasSelection: Boolean (read-only)` | `Boolean` | `__property bool HasSelection /* read-only */;` |  |
| `SearchResults: Integer (read-only)` | `Integer` | `__property int SearchResults /* read-only */;` |  |
| `SearchIndex: Integer (read-only)` | `Integer` | `__property int SearchIndex /* read-only */;` |  |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |  |
| `Scale: Double (read-only)` | `Double` | `__property double Scale /* read-only */;` |  |
| `ScrollX: Integer (read-only)` | `Integer` | `__property int ScrollX /* read-only */;` |  |
| `ScrollY: Integer (read-only)` | `Integer` | `__property int ScrollY /* read-only */;` |  |
| `DocumentWidth: Integer (read-only)` | `Integer` | `__property int DocumentWidth /* read-only */;` |  |
| `DocumentHeight: Integer (read-only)` | `Integer` | `__property int DocumentHeight /* read-only */;` |  |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureStart /* read-only */;` | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureEnd /* read-only */;` | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `MeasurePageIndex: Integer (read-only)` | `Integer` | `__property int MeasurePageIndex /* read-only */;` | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `RendererClass: TsgcPDFRendererGDIClass` | [TsgcPDFRendererGDIClass](../types/TsgcPDFRendererGDIClass.md) | `__property TsgcPDFRendererGDIClass RendererClass;` | Public property, not published. The class of the page renderer. Default TsgcPDFRendererGDI; nil restores the default. See Custom Renderer. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` | Standard VCL drag properties. Keep DragMode as dmManual (the default), because dmAutomatic starts a drag of the viewer itself on every click. Dropping items on the viewer only needs OnDragOver and OnDragDrop. |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` | Standard VCL drag properties. Keep DragMode as dmManual (the default), because dmAutomatic starts a drag of the viewer itself on every click. Dropping items on the viewer only needs OnDragOver and OnDragDrop. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` | Shows a TsgcPDFDocument that you own. Leave it empty to let the control load files itself. |
| `FileName: string` | `string` | `__property UnicodeString FileName;` | Loads a file (also at design time). |
| `PageIndex: Integer` | `Integer` | `__property int PageIndex;` | Current page, zero based. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | Zoom in percent. Setting it switches ZoomMode to zmCustom. |
| `ZoomMode: TsgcPDFViewerZoomMode` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) | `__property TsgcPDFViewerZoomMode ZoomMode;` | zmFitWidth (default), zmFitPage, zmActualSize, zmFitHeight or zmCustom. zmFitHeight makes the whole height of the current page fit the view height. The fit modes are computed again when the viewer is resized. |
| `ViewRotation: TsgcPDFViewerRotation` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) | `__property TsgcPDFViewerRotation ViewRotation;` | pvr0 (default), pvr90, pvr180 or pvr270: turns the view of every page 90 degrees at a time, clockwise, on top of the page's own /Rotate. The fit zoom modes, scrolling, the thumbnails, text selection, links, annotations and form fields follow it. The document is not changed and printing uses the page's own rotation. PageRotation returns the rotation shown. |
| `ViewMode: TsgcPDFViewerViewMode` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) | `__property TsgcPDFViewerViewMode ViewMode;` | pvmContinuous (default, all pages one below another), pvmSinglePage or pvmTwoPage. pvmTwoPage shows facing pages side by side (1 and 2, 3 and 4, and so on) scrolled continuously; the spreads read right to left when the document has /ViewerPreferences /Direction /R2L or the control is right to left. |
| `PageGap: Integer` | `Integer` | `__property int PageGap;` | Space between pages in pixels. Default 10. |
| `BackgroundColor: TColor` | `TColor` | `__property TColor BackgroundColor;` | Colour around the pages. Default clAppWorkSpace. |
| `ShowPageShadow: Boolean` | `Boolean` | `__property bool ShowPageShadow;` | Draws a shadow under every page. Default True. |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | `__property TsgcPDFPageBox PageBox;` | The page boundary shown. ppbCropBox (default) is the visible region; ppbMediaBox, ppbBleedBox, ppbTrimBox or ppbArtBox show that box instead. See Page Boxes. |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` | `__property TsgcPDFPageBoxes ShowPageBoxes;` | Outlines the boxes of the set over the pages, only those the page defines. Default []. |
| `OverprintPreview: Boolean` | `Boolean` | `__property bool OverprintPreview;` | Simulates overprint like the Overprint Preview of Acrobat. Default False. |
| `MediaBoxColor: TColor` | `TColor` | `__property TColor MediaBoxColor;` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. |
| `CropBoxColor: TColor` | `TColor` | `__property TColor CropBoxColor;` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. |
| `BleedBoxColor: TColor` | `TColor` | `__property TColor BleedBoxColor;` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. |
| `TrimBoxColor: TColor` | `TColor` | `__property TColor TrimBoxColor;` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. |
| `ArtBoxColor: TColor` | `TColor` | `__property TColor ArtBoxColor;` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | `__property TsgcPDFMeasureUnit MeasureUnit;` | Unit of the measure tool and the box hints: pmuPoints, pmuMillimeters (default), pmuCentimeters or pmuInches. |
| `MeasureMode: Boolean` | `Boolean` | `__property bool MeasureMode;` | A left button drag on a page measures a distance. Default False. See Viewer Inspection Tools. |
| `ShowPageBoxHints: Boolean` | `Boolean` | `__property bool ShowPageBoxHints;` | The hint over a page lists the boxes that contain the cursor with their size. Default False. |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` | Number of rendered pages kept in memory. Default 12. |
| `OpenLinksInBrowser: Boolean` | `Boolean` | `__property bool OpenLinksInBrowser;` | Opens http, https and mailto links with the default application. Default False. |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | `__property TsgcPDFViewerSelectionMode SelectionMode;` | psmText (default) selects text with the mouse, psmHand drags the pages, psmZoom zooms to an area: drag a rectangle over a page to fit it in the viewer, or click to zoom in one step around the clicked point. Escape cancels the drag. |
| `SelectionColor: TColor` | `TColor` | `__property TColor SelectionColor;` | Colours of the text selection, of all search matches and of the current match. |
| `SearchColor: TColor` | `TColor` | `__property TColor SearchColor;` | Colours of the text selection, of all search matches and of the current match. |
| `SearchCurrentColor: TColor` | `TColor` | `__property TColor SearchCurrentColor;` | Colours of the text selection, of all search matches and of the current match. |
| `FormFilling: Boolean` | `Boolean` | `__property bool FormFilling;` | Lets the user fill text fields, check boxes, radio buttons, list boxes and combo boxes. Default True. |
| `AnnotationEditing: Boolean` | `Boolean` | `__property bool AnnotationEditing;` | Lets the user select, move, resize and delete annotations, edit their text and add new ones. Links are then selected instead of followed. Setting it to False clears the selection and keeps the tool, because the tools also work while AnnotationEditing is False. Default False. |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | `__property TsgcPDFViewerAnnotationTool AnnotationTool;` | Tool for the next annotation placed on a page, whether AnnotationEditing is True or False: vatNone (default), vatNote, vatFreeText, vatHighlight, vatUnderline, vatStrikeOut, vatLine, vatArrow, vatSquare, vatCircle, vatInk or vatStamp. |
| `AnnotationAuthor: string` | `string` | `__property UnicodeString AnnotationAuthor;` | Author of the annotations and replies that the user adds. |
| `AnnotationColor: TColor` | `TColor` | `__property TColor AnnotationColor;` | Colour of new annotations. clDefault (default) uses the usual colour of each tool. |
| `AnnotationStampName: string` | `string` | `__property UnicodeString AnnotationStampName;` | Name of the stamp placed by vatStamp, such as Approved (default), Draft or Confidential. |
| `ShowAnnotationPopups: Boolean` | `Boolean` | `__property bool ShowAnnotationPopups;` | Opens a popup when an annotation with contents or replies is clicked. Default True. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | Paints the chrome of the viewer with the sgcUI application theme instead of its own colour properties. Default False. See Theme below. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` | Standard VCL drag and drop events. X and Y are client coordinates, DeviceToPage converts them to a page index and PDF user space. See Example: Signature Placement. |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` | Standard VCL drag and drop events. X and Y are client coordinates, DeviceToPage converts them to a page index and PDF user space. See Example: Signature Placement. |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` | Standard VCL drag and drop events. X and Y are client coordinates, DeviceToPage converts them to a page index and PDF user space. See Example: Signature Placement. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` | Standard VCL drag and drop events. X and Y are client coordinates, DeviceToPage converts them to a page index and PDF user space. See Example: Signature Placement. |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) | `__property TsgcPDFViewerPageMouseDownEvent OnPageMouseDown;` | A mouse button was pressed over a page. X and Y are in PDF user space. Set AHandled to True to take over the press: the viewer skips its own handling (selection, pan, zoom, measure, links, annotations and form fields) until the button is released. OnMouseMove and OnMouseUp still fire. |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | `__property TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove;` | The cursor moved over a page. X and Y are in PDF user space. |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) | `__property TsgcPDFViewerPaintPageEvent OnPaintPage;` | A page was painted on screen. Not fired when printing or rendering to a bitmap. ACanvas is the paint canvas and ARect the page rectangle in client coordinates. Draw on top of the page, mapping PDF user space to client coordinates with PageToDevice. Pen, Brush and Font are restored after the event. |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | `__property TsgcPDFViewerMeasureEvent OnMeasure;` | A measure drag finished. ADistance is in real points (1/72 inch), /UserUnit applied. |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | `__property TsgcPDFViewerPageBoxHintEvent OnPageBoxHint;` | The box hint under the cursor changed. Empty when the cursor left the pages. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | The current page changed. |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayerChange;` |  |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` | The zoom changed. |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | `__property TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom;` | Fired after the user zooms with SelectionMode psmZoom, after OnZoomChange. ARect is the dragged area in PDF user space, or an empty rectangle at the clicked point for a click. Not fired by ZoomToRect. Use it, for example, to switch back to the previous tool. |
| `OnSearchProgress: TsgcPDFViewerSearchProgressEvent` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) | `__property TsgcPDFViewerSearchProgressEvent OnSearchProgress;` | Called for every page while FindText searches. Set ACancel to stop. |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` | Passed to the document that LoadFromFile and LoadFromStream create, see TsgcPDFDocument.OnLoadProgress. Set ACancel to True to stop the load: EAbort is raised and the document shown before stays in the viewer. |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` | Called while a page is rendered on screen or by RenderPageToBitmap: APosition drawing operators of ATotal have been executed, about 100 calls per page at most. Not called for printing or thumbnails. Set ACancel to True to stop drawing the page; the page is not kept in the page cache and is drawn again on the next paint. |
| `OnFieldChange: TsgcPDFViewerFieldChangeEvent` | [TsgcPDFViewerFieldChangeEvent](../types/TsgcPDFViewerFieldChangeEvent.md) | `__property TsgcPDFViewerFieldChangeEvent OnFieldChange;` | The user changed the value of a form field. |
| `OnLinkClick: TsgcPDFViewerLinkClickEvent` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) | `__property TsgcPDFViewerLinkClickEvent OnLinkClick;` | A link was clicked. AURI is empty for a link to a page of the document. Set AHandled to True to cancel the default action. |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | `__property TsgcPDFViewerAnnotationClickEvent OnAnnotationClick;` | An annotation with contents or replies was clicked. Set AHandled to True to skip the popup. While AnnotationEditing is True, it fires on a double click on any annotation. |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationSelect;` | The selected annotation changed. AAnnotation is nil when the selection was cleared. |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationAdd;` | The user added an annotation with a tool, or a reply in the popup. |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationChange;` | The user moved, resized or edited an annotation. |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | `__property TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete;` | An annotation is about to be deleted with its replies. Set AAllow to False to keep it. |

## Methods

Delphi

```pascal
procedure LoadFromFile(const AFileName: string);
procedure LoadFromStream(AStream: TStream);
procedure Close;
procedure GotoPage(APageIndex: Integer);
procedure NextPage;
procedure PrevPage;
procedure FirstPage;
procedure LastPage;
procedure ZoomIn;
procedure ZoomOut;
procedure ZoomToRect(APageIndex: Integer; const ARect: TsgcPDFRect);
procedure Print(AFromPage: Integer = 0; AToPage: Integer = -1; const ATitle: string = '');
function PrintDialog(const ATitle: string = ''): Boolean;
procedure RenderPageToBitmap(APageIndex: Integer; ABitmap: TBitmap; AZoomPercent: Double = 100; ADPI: Integer = 0);
procedure RenderVisiblePages;
procedure ClearCache;
procedure RefreshLayout;
procedure RotateLeft;
procedure RotateRight;
procedure GetLayers(AList: TStrings);
procedure GetLayers(AList: TStrings; var ANumbers: TsgcPDFIntegerArray);
procedure SetLayerVisible(const AName: string; AVisible: Boolean);
procedure SetLayerVisible(AObjectNumber: Integer; AVisible: Boolean);
function LayerVisible(const AName: string): Boolean;
function LayerVisible(AObjectNumber: Integer): Boolean;
function DeviceToPage(X, Y: Integer; out APageIndex: Integer; out APDFX, APDFY: Double): Boolean;
function PageToDevice(APageIndex: Integer; APDFX, APDFY: Double): TPoint;
function PointsToUnit(AValue: Double; AUserUnit: Double = 1): Double;
function MeasureUnitName: string;
function PageBoxHint(APageIndex: Integer; X, Y: Double): string;
procedure ClearMeasure;
function GetPageRect(APageIndex: Integer): TRect;
function PageRotation(APageIndex: Integer): Integer;
function CachedPageCount: Integer;
function PageText(APageIndex: Integer): TsgcPDFTextExtractor;
procedure SelectText(APageIndex, AFirstChar, ACharCount: Integer);
procedure SelectPage(APageIndex: Integer);
procedure SelectAll;
procedure ClearSelection;
procedure CopyToClipboard;
function FindText(const AText: WideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean;
function FindNext: Boolean;
function FindPrevious: Boolean;
procedure ClearSearch;
function GetSearchMatch(AIndex: Integer): TsgcPDFViewerSearchMatch;
function WidgetCount: Integer;
function GetWidget(AIndex: Integer): TsgcPDFViewerWidget;
procedure EditWidget(AWidget: TsgcPDFViewerWidget);
function AnnotationAt(X, Y: Integer): TsgcPDFAnnotation;
procedure SelectAnnotation(AAnnotation: TsgcPDFAnnotation);
function DeleteSelectedAnnotation: Boolean;
procedure ShowAnnotationPopup(AAnnotation: TsgcPDFAnnotation);
procedure CloseAnnotationPopup;
procedure GotoAnnotation(AAnnotation: TsgcPDFAnnotation);
procedure AnnotationsChanged;
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
void __fastcall LoadFromStream(TStream * AStream);
void __fastcall Close();
void __fastcall GotoPage(int APageIndex);
void __fastcall NextPage();
void __fastcall PrevPage();
void __fastcall FirstPage();
void __fastcall LastPage();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall ZoomToRect(int APageIndex, const TsgcPDFRect &ARect);
void __fastcall Print(int AFromPage = 0, int AToPage = -1, const UnicodeString ATitle = '');
bool __fastcall PrintDialog(const UnicodeString ATitle = '');
void __fastcall RenderPageToBitmap(int APageIndex, TBitmap * ABitmap, double AZoomPercent = 100, int ADPI = 0);
void __fastcall RenderVisiblePages();
void __fastcall ClearCache();
void __fastcall RefreshLayout();
void __fastcall RotateLeft();
void __fastcall RotateRight();
void __fastcall GetLayers(TStrings * AList);
void __fastcall GetLayers(TStrings * AList, TsgcPDFIntegerArray &ANumbers);
void __fastcall SetLayerVisible(const UnicodeString AName, bool AVisible);
void __fastcall SetLayerVisible(int AObjectNumber, bool AVisible);
bool __fastcall LayerVisible(const UnicodeString AName);
bool __fastcall LayerVisible(int AObjectNumber);
bool __fastcall DeviceToPage(int X, int Y, int &APageIndex, double &APDFX, double &APDFY);
TPoint __fastcall PageToDevice(int APageIndex, double APDFX, double APDFY);
double __fastcall PointsToUnit(double AValue, double AUserUnit = 1);
UnicodeString __fastcall MeasureUnitName();
UnicodeString __fastcall PageBoxHint(int APageIndex, double X, double Y);
void __fastcall ClearMeasure();
TRect __fastcall GetPageRect(int APageIndex);
int __fastcall PageRotation(int APageIndex);
int __fastcall CachedPageCount();
TsgcPDFTextExtractor * __fastcall PageText(int APageIndex);
void __fastcall SelectText(int APageIndex, int AFirstChar, int ACharCount);
void __fastcall SelectPage(int APageIndex);
void __fastcall SelectAll();
void __fastcall ClearSelection();
void __fastcall CopyToClipboard();
bool __fastcall FindText(const WideString AText, bool ACaseSensitive = False, bool AWholeWord = False, bool ABackward = False);
bool __fastcall FindNext();
bool __fastcall FindPrevious();
void __fastcall ClearSearch();
TsgcPDFViewerSearchMatch __fastcall GetSearchMatch(int AIndex);
int __fastcall WidgetCount();
TsgcPDFViewerWidget * __fastcall GetWidget(int AIndex);
void __fastcall EditWidget(TsgcPDFViewerWidget * AWidget);
TsgcPDFAnnotation * __fastcall AnnotationAt(int X, int Y);
void __fastcall SelectAnnotation(TsgcPDFAnnotation * AAnnotation);
bool __fastcall DeleteSelectedAnnotation();
void __fastcall ShowAnnotationPopup(TsgcPDFAnnotation * AAnnotation);
void __fastcall CloseAnnotationPopup();
void __fastcall GotoAnnotation(TsgcPDFAnnotation * AAnnotation);
void __fastcall AnnotationsChanged();
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Open and close documents. |
| `LoadFromStream` | Open and close documents. |
| `Close` | Open and close documents. |
| `GotoPage` | Navigation. |
| `NextPage` | Navigation. |
| `PrevPage` | Navigation. |
| `FirstPage` | Navigation. |
| `LastPage` | Navigation. |
| `ZoomIn` | Change the zoom by one step. |
| `ZoomOut` | Change the zoom by one step. |
| `ZoomToRect` | Sets the zoom so that the area ARect of the page (PDF user space) fits the client area, and scrolls so that the area is centered. ZoomMode becomes zmCustom. |
| `Print` | Prints a page range (zero based, -1 is the last page) on the current printer, with annotations in print mode. |
| `PrintDialog` | Shows the print dialog (printer, all pages or a page range with the current page preset, copies, collate) and prints the chosen pages, every page with its own rotation (not ViewRotation) and fitted to the paper, with annotations in print mode. The copies are sent by the viewer, collated when asked, so every printer gives the same result. Returns False when the dialog is cancelled or no document is loaded. In .NET the dialog also offers the current page. Override the protected InitPrintDialog to change the dialog setup, ExecutePrintDialog to replace the dialog, or DoPrint(AFromPage, AToPage, ACopies, ACollate, ATitle) to change the print job. |
| `RenderPageToBitmap` | Renders a page into a VCL bitmap. |
| `RenderVisiblePages` | Page cache control. |
| `ClearCache` | Page cache control. |
| `RefreshLayout` | Reads the page geometry again and lays the pages out, keeping the current page. Call it after changing Rotate, a page box or UserUnit of a loaded page, or after adding pages. |
| `RotateLeft` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `RotateRight` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `DeviceToPage` | Convert between client pixels and PDF user space. |
| `PageToDevice` | Convert between client pixels and PDF user space. |
| `PointsToUnit` | Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in). |
| `MeasureUnitName` | Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in). |
| `PageBoxHint` | The boxes of a page that contain a PDF point, with their size in MeasureUnit. |
| `ClearMeasure` | Removes the measurement shown. |
| `GetPageRect` | Convert between client pixels and PDF user space. |
| `PageRotation` | Convert between client pixels and PDF user space. |
| `CachedPageCount` | Page cache control. |
| `PageText` | Text of a page with character positions (owned by the viewer). |
| `SelectText` | Text selection. SelectedText and HasSelection read the selection. |
| `SelectPage` | Text selection. SelectedText and HasSelection read the selection. |
| `SelectAll` | Text selection. SelectedText and HasSelection read the selection. |
| `ClearSelection` | Text selection. SelectedText and HasSelection read the selection. |
| `CopyToClipboard` | Text selection. SelectedText and HasSelection read the selection. |
| `FindText` | Finds and highlights every match in the document and scrolls to the first one. |
| `FindNext` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `FindPrevious` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `ClearSearch` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `GetSearchMatch` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `WidgetCount` | Access the form field widgets and start editing one. |
| `GetWidget` | Access the form field widgets and start editing one. |
| `EditWidget` | Access the form field widgets and start editing one. |
| `AnnotationAt` | The topmost annotation at a client point, nil when there is none. Replies, popups, form widgets and hidden annotations are skipped, and links are only returned while AnnotationEditing is True. |
| `SelectAnnotation` | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `DeleteSelectedAnnotation` | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `ShowAnnotationPopup` | Open the popup of an annotation from code, and close it. |
| `CloseAnnotationPopup` | Open the popup of an annotation from code, and close it. |
| `GotoAnnotation` | Scrolls the annotation into view. While AnnotationEditing is True it is also selected. |
| `AnnotationsChanged` | Call it after changing Document.Annotations in code. The viewer repaints and drops the selection or popup of a removed annotation. |

## Method details

### LoadFromFile

Open and close documents.

```pascal
procedure LoadFromFile(const AFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
```

### LoadFromStream

Open and close documents.

```pascal
procedure LoadFromStream(AStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * AStream);
```

### Close

Open and close documents.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

### GotoPage

Navigation.

```pascal
procedure GotoPage(APageIndex: Integer);
```

```cpp
void __fastcall GotoPage(int APageIndex);
```

### NextPage

Navigation.

```pascal
procedure NextPage;
```

```cpp
void __fastcall NextPage();
```

### PrevPage

Navigation.

```pascal
procedure PrevPage;
```

```cpp
void __fastcall PrevPage();
```

### FirstPage

Navigation.

```pascal
procedure FirstPage;
```

```cpp
void __fastcall FirstPage();
```

### LastPage

Navigation.

```pascal
procedure LastPage;
```

```cpp
void __fastcall LastPage();
```

### ZoomIn

Change the zoom by one step.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Change the zoom by one step.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### ZoomToRect

Sets the zoom so that the area ARect of the page (PDF user space) fits the client area, and scrolls so that the area is centered. ZoomMode becomes zmCustom.

```pascal
procedure ZoomToRect(APageIndex: Integer; const ARect: TsgcPDFRect);
```

```cpp
void __fastcall ZoomToRect(int APageIndex, const TsgcPDFRect &ARect);
```

### Print

Prints a page range (zero based, -1 is the last page) on the current printer, with annotations in print mode.

```pascal
procedure Print(AFromPage: Integer = 0; AToPage: Integer = -1; const ATitle: string = '');
```

```cpp
void __fastcall Print(int AFromPage = 0, int AToPage = -1, const UnicodeString ATitle = '');
```

### PrintDialog

Shows the print dialog (printer, all pages or a page range with the current page preset, copies, collate) and prints the chosen pages, every page with its own rotation (not ViewRotation) and fitted to the paper, with annotations in print mode. The copies are sent by the viewer, collated when asked, so every printer gives the same result. Returns False when the dialog is cancelled or no document is loaded. In .NET the dialog also offers the current page. Override the protected InitPrintDialog to change the dialog setup, ExecutePrintDialog to replace the dialog, or DoPrint(AFromPage, AToPage, ACopies, ACollate, ATitle) to change the print job.

```pascal
function PrintDialog(const ATitle: string = ''): Boolean;
```

```cpp
bool __fastcall PrintDialog(const UnicodeString ATitle = '');
```

### RenderPageToBitmap

Renders a page into a VCL bitmap.

```pascal
procedure RenderPageToBitmap(APageIndex: Integer; ABitmap: TBitmap; AZoomPercent: Double = 100; ADPI: Integer = 0);
```

```cpp
void __fastcall RenderPageToBitmap(int APageIndex, TBitmap * ABitmap, double AZoomPercent = 100, int ADPI = 0);
```

### RenderVisiblePages

Page cache control.

```pascal
procedure RenderVisiblePages;
```

```cpp
void __fastcall RenderVisiblePages();
```

### ClearCache

Page cache control.

```pascal
procedure ClearCache;
```

```cpp
void __fastcall ClearCache();
```

### RefreshLayout

Reads the page geometry again and lays the pages out, keeping the current page. Call it after changing Rotate, a page box or UserUnit of a loaded page, or after adding pages.

```pascal
procedure RefreshLayout;
```

```cpp
void __fastcall RefreshLayout();
```

### RotateLeft

Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed.

```pascal
procedure RotateLeft;
```

```cpp
void __fastcall RotateLeft();
```

### RotateRight

Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed.

```pascal
procedure RotateRight;
```

```cpp
void __fastcall RotateRight();
```

### DeviceToPage

Convert between client pixels and PDF user space.

```pascal
function DeviceToPage(X, Y: Integer; out APageIndex: Integer; out APDFX, APDFY: Double): Boolean;
```

```cpp
bool __fastcall DeviceToPage(int X, int Y, int &APageIndex, double &APDFX, double &APDFY);
```

### PageToDevice

Convert between client pixels and PDF user space.

```pascal
function PageToDevice(APageIndex: Integer; APDFX, APDFY: Double): TPoint;
```

```cpp
TPoint __fastcall PageToDevice(int APageIndex, double APDFX, double APDFY);
```

### PointsToUnit

Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in).

```pascal
function PointsToUnit(AValue: Double; AUserUnit: Double = 1): Double;
```

```cpp
double __fastcall PointsToUnit(double AValue, double AUserUnit = 1);
```

### MeasureUnitName

Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in).

```pascal
function MeasureUnitName: string;
```

```cpp
UnicodeString __fastcall MeasureUnitName();
```

### PageBoxHint

The boxes of a page that contain a PDF point, with their size in MeasureUnit.

```pascal
function PageBoxHint(APageIndex: Integer; X, Y: Double): string;
```

```cpp
UnicodeString __fastcall PageBoxHint(int APageIndex, double X, double Y);
```

### ClearMeasure

Removes the measurement shown.

```pascal
procedure ClearMeasure;
```

```cpp
void __fastcall ClearMeasure();
```

### GetPageRect

Convert between client pixels and PDF user space.

```pascal
function GetPageRect(APageIndex: Integer): TRect;
```

```cpp
TRect __fastcall GetPageRect(int APageIndex);
```

### PageRotation

Convert between client pixels and PDF user space.

```pascal
function PageRotation(APageIndex: Integer): Integer;
```

```cpp
int __fastcall PageRotation(int APageIndex);
```

### CachedPageCount

Page cache control.

```pascal
function CachedPageCount: Integer;
```

```cpp
int __fastcall CachedPageCount();
```

### PageText

Text of a page with character positions (owned by the viewer).

```pascal
function PageText(APageIndex: Integer): TsgcPDFTextExtractor;
```

```cpp
TsgcPDFTextExtractor * __fastcall PageText(int APageIndex);
```

### SelectText

Text selection. SelectedText and HasSelection read the selection.

```pascal
procedure SelectText(APageIndex, AFirstChar, ACharCount: Integer);
```

```cpp
void __fastcall SelectText(int APageIndex, int AFirstChar, int ACharCount);
```

### SelectPage

Text selection. SelectedText and HasSelection read the selection.

```pascal
procedure SelectPage(APageIndex: Integer);
```

```cpp
void __fastcall SelectPage(int APageIndex);
```

### SelectAll

Text selection. SelectedText and HasSelection read the selection.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### ClearSelection

Text selection. SelectedText and HasSelection read the selection.

```pascal
procedure ClearSelection;
```

```cpp
void __fastcall ClearSelection();
```

### CopyToClipboard

Text selection. SelectedText and HasSelection read the selection.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### FindText

Finds and highlights every match in the document and scrolls to the first one.

```pascal
function FindText(const AText: WideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean;
```

```cpp
bool __fastcall FindText(const WideString AText, bool ACaseSensitive = False, bool AWholeWord = False, bool ABackward = False);
```

### FindNext

Move between matches. SearchResults is the number of matches and SearchIndex the current one.

```pascal
function FindNext: Boolean;
```

```cpp
bool __fastcall FindNext();
```

### FindPrevious

Move between matches. SearchResults is the number of matches and SearchIndex the current one.

```pascal
function FindPrevious: Boolean;
```

```cpp
bool __fastcall FindPrevious();
```

### ClearSearch

Move between matches. SearchResults is the number of matches and SearchIndex the current one.

```pascal
procedure ClearSearch;
```

```cpp
void __fastcall ClearSearch();
```

### GetSearchMatch

Move between matches. SearchResults is the number of matches and SearchIndex the current one.

```pascal
function GetSearchMatch(AIndex: Integer): TsgcPDFViewerSearchMatch;
```

```cpp
TsgcPDFViewerSearchMatch __fastcall GetSearchMatch(int AIndex);
```

### WidgetCount

Access the form field widgets and start editing one.

```pascal
function WidgetCount: Integer;
```

```cpp
int __fastcall WidgetCount();
```

### GetWidget

Access the form field widgets and start editing one.

```pascal
function GetWidget(AIndex: Integer): TsgcPDFViewerWidget;
```

```cpp
TsgcPDFViewerWidget * __fastcall GetWidget(int AIndex);
```

### EditWidget

Access the form field widgets and start editing one.

```pascal
procedure EditWidget(AWidget: TsgcPDFViewerWidget);
```

```cpp
void __fastcall EditWidget(TsgcPDFViewerWidget * AWidget);
```

### AnnotationAt

The topmost annotation at a client point, nil when there is none. Replies, popups, form widgets and hidden annotations are skipped, and links are only returned while AnnotationEditing is True.

```pascal
function AnnotationAt(X, Y: Integer): TsgcPDFAnnotation;
```

```cpp
TsgcPDFAnnotation * __fastcall AnnotationAt(int X, int Y);
```

### SelectAnnotation

The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted.

```pascal
procedure SelectAnnotation(AAnnotation: TsgcPDFAnnotation);
```

```cpp
void __fastcall SelectAnnotation(TsgcPDFAnnotation * AAnnotation);
```

### DeleteSelectedAnnotation

The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted.

```pascal
function DeleteSelectedAnnotation: Boolean;
```

```cpp
bool __fastcall DeleteSelectedAnnotation();
```

### ShowAnnotationPopup

Open the popup of an annotation from code, and close it.

```pascal
procedure ShowAnnotationPopup(AAnnotation: TsgcPDFAnnotation);
```

```cpp
void __fastcall ShowAnnotationPopup(TsgcPDFAnnotation * AAnnotation);
```

### CloseAnnotationPopup

Open the popup of an annotation from code, and close it.

```pascal
procedure CloseAnnotationPopup;
```

```cpp
void __fastcall CloseAnnotationPopup();
```

### GotoAnnotation

Scrolls the annotation into view. While AnnotationEditing is True it is also selected.

```pascal
procedure GotoAnnotation(AAnnotation: TsgcPDFAnnotation);
```

```cpp
void __fastcall GotoAnnotation(TsgcPDFAnnotation * AAnnotation);
```

### AnnotationsChanged

Call it after changing Document.Annotations in code. The viewer repaints and drops the selection or popup of a removed annotation.

```pascal
procedure AnnotationsChanged;
```

```cpp
void __fastcall AnnotationsChanged();
```

