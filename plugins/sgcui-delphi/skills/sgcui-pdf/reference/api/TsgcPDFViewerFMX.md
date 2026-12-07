# TsgcPDFViewerFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFViewerFMX** (unit sgcPDF_ViewerFMX) is a FireMonkey control that shows PDF documents on Windows, macOS, iOS, Android and Linux (FMXLinux). Pages are drawn by the pure Pascal software rasterizer (TsgcPDFRendererRaster with FMX bitmap output) in a continuous vertical layout by default, or in a single page or two page layout (`ViewMode`), and kept in a bounded page cache. It needs Delphi XE5 or newer and is installed by the FMX packages, on the **sgcPDF** palette page.

### Public Methods

Prepress: RefreshLayout (call it after changing Rotate, a page box or UserUnit of a loaded page, or after adding pages), ClearMeasure, PointsToUnit, MeasureUnitName and PageBoxHint, and the read only MeasureStart, MeasureEnd and MeasurePageIndex. See Viewer Inspection Tools.

LoadFromFile, LoadFromStream, Close, GotoPage, NextPage, PrevPage, FirstPage, LastPage, ZoomIn, ZoomOut, ZoomToRect, ClearCache, SetScrollPosition, GetPageRect, DeviceToPage, PageToDevice, PageRotation and CachedPageCount. Layers (optional content): GetLayers, SetLayerVisible and LayerVisible, as in TsgcPDFViewerControl. Read only: PageCount, ScrollX, ScrollY, ContentWidth, ContentHeight and FileName.

Search, as in TsgcPDFViewerControl: `FindText(const AText: WideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean` finds and highlights every match in the document and scrolls to the first one, or to the last one with ABackward. FindNext and FindPrevious move between the matches and wrap around, ClearSearch removes them, and GetSearchMatch(AIndex) returns a TsgcPDFViewerSearchMatch record (PageIndex, FirstChar and CharCount). The read only SearchResults is the number of matches and SearchIndex the current one, -1 without matches. The search is synchronous. Loading another document, Close and RefreshLayout drop the matches.

`RotateLeft` and `RotateRight` turn the view 90 degrees counterclockwise or clockwise: they change ViewRotation. The document is not changed.

`Print(AFromPage: Integer = 0; AToPage: Integer = -1; const ATitle: string = '')` prints a page range (zero based, -1 is the last page) on the current printer, and `PrintDialog(const ATitle: string = ''): Boolean` shows the FireMonkey print dialog (printer, all pages or a page range with the current page preset, copies, collate) and prints the chosen pages; it returns False when the dialog is cancelled or no document is loaded. Every page prints with its own rotation (not ViewRotation), fitted to the paper, with annotations in print mode; the copies are sent by the viewer, collated when asked. Printing works on Windows and macOS; on iOS and Android Print does nothing and PrintDialog returns False, so cross platform code compiles unchanged. The protected InitPrintDialog, ExecutePrintDialog and DoPrint can be overridden.

`ZoomToRect(APageIndex: Integer; const ARect: TsgcPDFRect)` sets the zoom so that the area ARect of the page (PDF user space) fits the control, and scrolls so that the area is centred. ZoomMode becomes fzmCustom. psmZoom calls it when a drag ends.

Annotations: AnnotationAt(X, Y: Single), SelectedAnnotation (read and write), SelectAnnotation, DeleteSelectedAnnotation (returns True when the annotation was deleted), ShowAnnotationPopup, CloseAnnotationPopup, GotoAnnotation and AnnotationsChanged, which you call after changing Document.Annotations in code. They work as in TsgcPDFViewerControl: DeleteSelectedAnnotation works only while AnnotationEditing is True, and GotoAnnotation scrolls the annotation into view and, while AnnotationEditing is True, also selects it.

RendererClass: TsgcPDFRendererFMXClass is a public property, not published, with the default TsgcPDFRendererFMX. See Custom Renderer.

### Touch, Mouse and Keyboard

- Drag with the finger or the mouse to scroll and pan (SelectionMode psmText or psmHand).
- With SelectionMode psmZoom, a mouse drag on a page draws the zoom rectangle and a click zooms in one step. On touch devices a long press and then a drag draws the rectangle, and a plain finger drag still pans. The control adds the LongTap interactive gesture only while SelectionMode is psmZoom, so the gestures of psmText and psmHand do not change.
- In psmZoom a tap or click on a link follows the link and never starts a rectangle. A click on an annotation with contents or replies runs its click as usual, and a drag that starts on it zooms. Measuring (MeasureMode) and the annotation tools take priority over psmZoom.
- Pinch to zoom (the control enables the Zoom interactive gesture).
- Mouse wheel scrolls, Shift + wheel scrolls sideways, Ctrl + wheel zooms.
- Page Up, Page Down, Home, End and the arrow keys navigate.
- In fvmSinglePage the mouse wheel and Page Up / Page Down at the top or bottom edge of the page, and Left / Right when the whole page width is visible, move to the previous or next page.
- While AnnotationEditing is False, tap a link to follow it, and tap an annotation with contents or replies to open its popup.
- While AnnotationEditing is True, a tap selects an annotation and a tap on empty space clears the selection. A double click fires OnAnnotationClick and opens the popup, unless AHandled is set to True or ShowAnnotationPopups is False. A drag on the selected annotation moves it, a drag on one of its handles resizes it, and a drag anywhere else pans. Delete removes the selected annotation, and the arrow keys move it by 1 point, or by 10 points with Shift.
- Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the annotation popup, clears the selection and cancels the annotation tool.
- OnPageMouseDown fires before the viewer handles a press over a page. Set AHandled to True to handle the press yourself: the viewer does not pan, zoom, measure, run an annotation tool or edit annotations until the button is released, and OnMouseMove and OnMouseUp still fire. OnMouseMove fires after the viewer has set its own cursor, so a handler can change Cursor, for example to crSizeAll over an object drawn in OnPaintPage. The viewer changes Cursor only when the cursor it wants changes, so the handler must also set it back when the pointer leaves the object.

### Example

```pascal
constructor TMainForm.CreateViewer(AOwner: TComponent);
begin
  CreateNew(AOwner);
  FViewer := TsgcPDFViewerFMX.Create(Self);
  FViewer.Parent := Self;
  FViewer.Align := TAlignLayout.Client;
  FViewer.ZoomMode := fzmFitWidth;
  FViewer.BackgroundColor := TAlphaColors.Lightgray;
  FViewer.OnPageChange := OnPageChangeEvent;
  // on mobile, open a file from the application documents folder
  FViewer.LoadFromFile('sample.pdf');
end;

procedure TMainForm.OnPageChangeEvent(Sender: TObject);
begin
  Caption := Format('Page %d of %d', [FViewer.PageIndex + 1,
    FViewer.PageCount]);
end;
```

```cpp
__fastcall TMainForm::TMainForm(TComponent *AOwner)
  : TForm(AOwner, 0) // CreateNew
{
  FViewer = new TsgcPDFViewerFMX(this);
  FViewer->Parent = this;
  FViewer->Align = TAlignLayout::Client;
  FViewer->ZoomMode = fzmFitWidth;
  FViewer->BackgroundColor = TAlphaColors::Lightgray;
  FViewer->OnPageChange = OnPageChangeEvent;
  // on mobile, open a file from the application documents folder
  FViewer->LoadFromFile("sample.pdf");
}

void __fastcall TMainForm::OnPageChangeEvent(TObject *Sender)
{
  Caption = Format("Page %d of %d", ARRAYOFCONST((FViewer->PageIndex + 1,
    FViewer->PageCount)));
}
```

### Example: View Mode

```pascal
FViewer.LoadFromFile('sample.pdf');
// pages side by side in pairs (1-2, 3-4)
FViewer.ViewMode := fvmTwoPage;
// only the current page, then the next page
FViewer.ViewMode := fvmSinglePage;
FViewer.NextPage;
// back to the default layout, the current page is kept
FViewer.ViewMode := fvmContinuous;
```

### Example: Marquee Zoom

A check box switches the viewer between panning and marquee zoom, and OnMarqueeZoom shows the new zoom and switches back to panning after one zoom. ZoomToRect zooms to a known area from code. The PDFViewerFMX demo has the same check box.

```pascal
// FormCreate
chkMarquee.Text := 'Marquee zoom';
chkMarquee.OnChange := chkMarqueeChange;
FViewer.OnMarqueeZoom := OnMarqueeZoomEvent;

procedure TMainForm.chkMarqueeChange(Sender: TObject);
begin
  if chkMarquee.IsChecked then
    FViewer.SelectionMode := psmZoom
  else
    FViewer.SelectionMode := psmText;
end;

procedure TMainForm.OnMarqueeZoomEvent(Sender: TObject; APageIndex: Integer;
  const ARect: TsgcPDFRect);
begin
  lblStatus.Text := Format('Page %d, zoom %.0f%%', [APageIndex + 1,
    FViewer.Zoom * 100]);
  // one zoom, then back to panning
  chkMarquee.IsChecked := False;
end;

procedure TMainForm.ZoomToTitleBlock;
begin
  // the lower right 200 x 100 points of the first page
  FViewer.ZoomToRect(0, sgcPDFRect(395, 0, 595, 100));
end;
```

```cpp
// constructor or FormCreate
chkMarquee->Text = "Marquee zoom";
chkMarquee->OnChange = chkMarqueeChange;
FViewer->OnMarqueeZoom = OnMarqueeZoomEvent;

void __fastcall TMainForm::chkMarqueeChange(TObject *Sender)
{
  FViewer->SelectionMode = chkMarquee->IsChecked ? psmZoom : psmText;
}

void __fastcall TMainForm::OnMarqueeZoomEvent(TObject *Sender, int APageIndex,
  const TsgcPDFRect &ARect)
{
  lblStatus->Text = Format("Page %d, zoom %.0f%%", ARRAYOFCONST((APageIndex + 1,
    (Extended)(FViewer->Zoom * 100))));
  // one zoom, then back to panning
  chkMarquee->IsChecked = false;
}

void __fastcall TMainForm::ZoomToTitleBlock()
{
  // the lower right 200 x 100 points of the first page
  FViewer->ZoomToRect(0, sgcPDFRect(395, 0, 595, 100));
}
```

### Example: Search

```pascal
procedure TMainForm.DoSearchProgress(Sender: TObject; APageIndex,
  APageCount: Integer; var ACancel: Boolean);
begin
  Caption := Format('Searching page %d of %d', [APageIndex + 1, APageCount]);
end;

procedure TMainForm.FindInvoice;
var
  vMatch: TsgcPDFViewerSearchMatch;
begin
  FViewer.SearchColor := $60FFFF80; // all the matches
  FViewer.SearchCurrentColor := $80FFA040; // the current match
  FViewer.OnSearchProgress := DoSearchProgress;
  // every match of the document is highlighted, the first one is shown
  if FViewer.FindText('invoice', False, True) then
  begin
    vMatch := FViewer.GetSearchMatch(FViewer.SearchIndex);
    Caption := Format('Match %d of %d on page %d', [FViewer.SearchIndex + 1,
      FViewer.SearchResults, vMatch.PageIndex + 1]);
    FViewer.FindNext; // the next match, wraps around
    FViewer.FindPrevious; // back again
  end;
end;
```

### Annotations

The FMX viewer has the same annotation support as TsgcPDFViewerControl, with the same tools and events. Tapping or clicking an annotation that has contents or replies opens a popup with its author, date, contents and replies. While AnnotationEditing is True the popup text can be edited and its Reply box adds a reply written by AnnotationAuthor.

- While AnnotationEditing is True, a tap or click selects an annotation and a double click fires OnAnnotationClick and opens its popup, unless AHandled is set to True or ShowAnnotationPopups is False. A drag on the selected annotation moves it, its handles resize it and Delete removes it with its replies. The arrow keys move the selected annotation by 1 point, or by 10 points with Shift. Each change fires OnAnnotationChange.
- Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the popup, clears the selection and cancels the current tool.
- AnnotationTool places one annotation with a tap or a drag and then goes back to vatNone. While AnnotationEditing is True, the new annotation is selected. A new note opens its popup, when ShowAnnotationPopups is True, so that its text can be typed. A new free text opens an in-place editor. Ctrl+Enter, or a tap outside the editor, adds the annotation with the typed text. Esc, or an empty text, drops it.
- The FMX viewer has no text selection, so vatHighlight, vatUnderline and vatStrikeOut mark the text inside the rectangle you drag, one quadrilateral per line. When the rectangle holds no text, nothing is added and the tool stays active.
- Positions are in control coordinates (Single): AnnotationAt(X, Y) and PageToDevice(APageIndex, APDFX, APDFY): TPointF.

Saving stays the job of the application, as in the VCL viewer: call `Document.SaveIncremental` or `Document.SaveToFile` when `Document.Annotations.Modified` is True. After saving, `Document.Annotations.ResetModified` clears that flag, and the next save still writes every change made since the document was loaded. See Annotations. To show the annotations as a list of comments next to the viewer, link a TsgcPDFCommentsViewFMX to it.

### Example: Annotations

```pascal
procedure TMainForm.SetupAnnotations;
begin
  FViewer.AnnotationEditing := True;
  FViewer.AnnotationAuthor := 'Reviewer';
  // TAlphaColorRec.Null (the default) uses the usual colour of each tool
  FViewer.AnnotationColor := TAlphaColorRec.Red;
  FViewer.OnAnnotationAdd := OnAnnotationAddEvent;
  FViewer.OnAnnotationChange := OnAnnotationChangeEvent;
  FViewer.OnAnnotationDelete := OnAnnotationDeleteEvent;
end;

procedure TMainForm.HighlightButtonClick(Sender: TObject);
begin
  // drag a rectangle over the text to highlight it
  FViewer.AnnotationTool := vatHighlight;
end;

procedure TMainForm.SaveButtonClick(Sender: TObject);
begin
  if FViewer.Document.Annotations.Modified then
    FViewer.Document.SaveIncremental(TPath.Combine(TPath.GetDocumentsPath,
      'reviewed.pdf'));
end;

procedure TMainForm.OnAnnotationAddEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation);
begin
  Caption := Format('%s added on page %d', [AAnnotation.ClassName,
    AAnnotation.PageIndex + 1]);
end;

procedure TMainForm.OnAnnotationChangeEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation);
begin
  Caption := 'Changed: ' + AAnnotation.Contents;
end;

procedure TMainForm.OnAnnotationDeleteEvent(Sender: TObject;
  AAnnotation: TsgcPDFAnnotation; var AAllow: Boolean);
begin
  // only the annotations of this user can be deleted
  AAllow := AAnnotation.Author = FViewer.AnnotationAuthor;
end;
```

```cpp
void __fastcall TMainForm::SetupAnnotations()
{
  FViewer->AnnotationEditing = true;
  FViewer->AnnotationAuthor = "Reviewer";
  // TAlphaColorRec::Null (the default) uses the usual colour of each tool
  FViewer->AnnotationColor = TAlphaColorRec::Red;
  FViewer->OnAnnotationAdd = OnAnnotationAddEvent;
  FViewer->OnAnnotationChange = OnAnnotationChangeEvent;
  FViewer->OnAnnotationDelete = OnAnnotationDeleteEvent;
}

void __fastcall TMainForm::HighlightButtonClick(TObject *Sender)
{
  // drag a rectangle over the text to highlight it
  FViewer->AnnotationTool = vatHighlight;
}

void __fastcall TMainForm::SaveButtonClick(TObject *Sender)
{
  if (FViewer->Document->Annotations->Modified)
    // qualified: FMX.Objects declares a TPath shape too
    FViewer->Document->SaveIncremental(System::Ioutils::TPath::Combine(
      System::Ioutils::TPath::GetDocumentsPath(), "reviewed.pdf"));
}

void __fastcall TMainForm::OnAnnotationAddEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation)
{
  Caption = Format("%s added on page %d",
    ARRAYOFCONST((String(AAnnotation->ClassName()), AAnnotation->PageIndex + 1)));
}

void __fastcall TMainForm::OnAnnotationChangeEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation)
{
  Caption = "Changed: " + String(AAnnotation->Contents);
}

void __fastcall TMainForm::OnAnnotationDeleteEvent(TObject *Sender, TsgcPDFAnnotation *AAnnotation,
  bool &AAllow)
{
  // only the annotations of this user can be deleted
  AAllow = String(AAnnotation->Author) == FViewer->AnnotationAuthor;
}
```

### Rendering to an FMX Bitmap

**TsgcPDFRendererFMX** (unit sgcPDF_Renderer_FMX) renders a page into an FMX TBitmap, for example for a custom preview or to share a page image. Text in fonts that are not embedded and not available as TrueType files is drawn with the FMX text layout of the platform.

```pascal
procedure RenderPageToFMXBitmap(ADocument: TsgcPDFDocument;
  APageIndex: Integer; ABitmap: TBitmap);
var
  oRenderer: TsgcPDFRendererFMX;
begin
  oRenderer := TsgcPDFRendererFMX.Create;
  try
    // 800 x 1131 pixels, the bitmap is resized to the page raster
    oRenderer.RenderPageToBitmap(ADocument.Parser,
      ADocument.Pages[APageIndex].PageDict, 800, 1131, ABitmap);
  finally
    oRenderer.Free;
  end;
end;
```

```cpp
void RenderPageToFMXBitmap(TsgcPDFDocument *ADocument, int APageIndex,
  Fmx::Graphics::TBitmap *ABitmap)
{
  TsgcPDFRendererFMX *oRenderer = new TsgcPDFRendererFMX();
  try
  {
    // 800 x 1131 pixels, the bitmap is resized to the page raster
    oRenderer->RenderPageToBitmap(ADocument->Parser,
      ADocument->Pages[APageIndex]->PageDict, 800, 1131, ABitmap);
  }
  __finally
  {
    delete oRenderer;
  }
}
```

Text selection and form filling are available in the VCL viewer only.

### Custom Renderer

The viewer creates its page renderer from **RendererClass** (`class of TsgcPDFRendererFMX`), by default TsgcPDFRendererFMX. Assigning a class frees the current renderer, clears the page cache and repaints the viewer. The new renderer gets PageBox, OverprintPreview and the layer visibility applied again. Assign nil to restore the default. In TsgcPDFRendererFMX the constructor, `RenderPageToImage` and `RenderPageToBitmap` are virtual, and the new virtual `RenderPage(AParser: TsgcPDFParser; APage: TsgcPDFPage; ARenderWidth, ARenderHeight: Integer)` is the method the viewer calls for every page it draws, so override it in your descendant.

```pascal
type
  TMyRenderer = class(TsgcPDFRendererFMX)
  public
    procedure RenderPage(AParser: TsgcPDFParser; APage: TsgcPDFPage;
      ARenderWidth, ARenderHeight: Integer); override;
  end;

procedure TMyRenderer.RenderPage(AParser: TsgcPDFParser; APage: TsgcPDFPage;
  ARenderWidth, ARenderHeight: Integer);
begin
  inherited;
  // add your own drawing here, after the page has been rendered
end;

// plug it into the viewer
FViewer.RendererClass := TMyRenderer;
```

```cpp
class TMyRenderer : public TsgcPDFRendererFMX
{
public:
  virtual void __fastcall RenderPage(TsgcPDFParser* AParser, TsgcPDFPage* APage,
    int ARenderWidth, int ARenderHeight);
};

void __fastcall TMyRenderer::RenderPage(TsgcPDFParser* AParser, TsgcPDFPage* APage,
  int ARenderWidth, int ARenderHeight)
{
  TsgcPDFRendererFMX::RenderPage(AParser, APage, ARenderWidth, ARenderHeight);
  // add your own drawing here, after the page has been rendered
}

// plug it into the viewer
FViewer->RendererClass = __classid(TMyRenderer);
```

### Example: Signature Placement

Signature stamps are dragged from a list box onto a page, moved with the mouse, and their page and rectangle are passed to the signer. Each stamp is a record in PDF user space (points), so it follows zoom, scrolling and page rotation. With AllowDrag set, the list box starts a drag when the user presses its selected item, and Data.Source is that TListBoxItem. FireMonkey drops on the control under the pointer, so the viewer needs HitTest, Visible and Enabled set to True, and its OnDragOver handler must set Operation to TDragOperation.Copy or TDragOperation.Move, or the drop is refused. Point in OnDragDrop is in local coordinates of the control, and DeviceToPage maps it to a page and PDF user space. OnPaintPage draws the stamps, and OnPageMouseDown takes over a press on a stamp to move it. Assign the handlers to the viewer events, in code or in the Object Inspector, and add System.Math to the uses clause for Min and Max.

```pascal
type
  TStamp = record
    Page: Integer;                    // zero based, as in the viewer
    Left, Bottom, Right, Top: Double; // PDF points
    Caption: string;
  end;

const
  STAMP_W = 200;
  STAMP_H = 60;

// TMainForm private: FStamps: array of TStamp; FMoving: Integer;
//   FGrabX, FGrabY: Double; and the methods below

procedure TMainForm.FormCreate(Sender: TObject);
begin
  FMoving := -1;
  lstStamps.AllowDrag := True; // drag source: press the selected stamp and drag it
  FViewer.LoadFromFile('contract.pdf');
  // automatic positioning: bottom right of the last page, the user can move it
  AddStamp(FViewer.PageCount - 1, 450, 80, 'Signature');
end;

procedure TMainForm.MoveStamp(AIndex, APage: Integer; ALeft, ABottom: Double);
begin
  FStamps[AIndex].Page := APage;
  FStamps[AIndex].Left := ALeft;
  FStamps[AIndex].Bottom := ABottom;
  FStamps[AIndex].Right := ALeft + STAMP_W;
  FStamps[AIndex].Top := ABottom + STAMP_H;
  FViewer.Repaint;
end;

procedure TMainForm.AddStamp(APage: Integer; X, Y: Double; const ACaption: string);
begin
  SetLength(FStamps, Length(FStamps) + 1);
  FStamps[High(FStamps)].Caption := ACaption;
  MoveStamp(High(FStamps), APage, X - STAMP_W / 2, Y - STAMP_H / 2); // centred
end;

function TMainForm.StampAt(APage: Integer; X, Y: Double): Integer;
begin
  Result := High(FStamps); // the last one added is on top
  while (Result >= 0) and not ((FStamps[Result].Page = APage) and
    (X >= FStamps[Result].Left) and (X <= FStamps[Result].Right) and
    (Y >= FStamps[Result].Bottom) and (Y <= FStamps[Result].Top)) do
    Dec(Result);
end;

procedure TMainForm.ViewerDragOver(Sender: TObject; const Data: TDragObject;
  const Point: TPointF; var Operation: TDragOperation);
var
  LPage: Integer;
  LX, LY: Double;
begin
  // without Copy or Move FireMonkey refuses the drop: accept it over a page only
  if (Data.Source is TListBoxItem) and
    FViewer.DeviceToPage(Point.X, Point.Y, LPage, LX, LY) then
    Operation := TDragOperation.Copy
  else
    Operation := TDragOperation.None;
end;

procedure TMainForm.ViewerDragDrop(Sender: TObject; const Data: TDragObject;
  const Point: TPointF);
var
  LPage: Integer;
  LX, LY: Double;
begin
  if (Data.Source is TListBoxItem) and
    FViewer.DeviceToPage(Point.X, Point.Y, LPage, LX, LY) then
    AddStamp(LPage, LX, LY, TListBoxItem(Data.Source).Text);
end;

procedure TMainForm.ViewerPaintPage(Sender: TObject; ACanvas: TCanvas;
  APageIndex: Integer; const ARect: TRectF);
var
  i: Integer;
  P1, P2: TPointF;
  R: TRectF;
begin
  // the viewer restores the canvas state after the event
  ACanvas.Stroke.Kind := TBrushKind.Solid;
  ACanvas.Stroke.Color := TAlphaColors.Blue;
  ACanvas.Fill.Kind := TBrushKind.Solid;
  ACanvas.Fill.Color := TAlphaColors.Blue;
  for i := 0 to High(FStamps) do
    if FStamps[i].Page = APageIndex then
    begin
      // map two opposite corners and normalise, the page can be rotated
      P1 := FViewer.PageToDevice(APageIndex, FStamps[i].Left, FStamps[i].Bottom);
      P2 := FViewer.PageToDevice(APageIndex, FStamps[i].Right, FStamps[i].Top);
      R := RectF(Min(P1.X, P2.X), Min(P1.Y, P2.Y), Max(P1.X, P2.X), Max(P1.Y, P2.Y));
      ACanvas.FillRect(R, 0, 0, AllCorners, 0.15);
      ACanvas.DrawRect(R, 0, 0, AllCorners, 1);
      ACanvas.FillText(R, FStamps[i].Caption, False, 1, [], TTextAlign.Center,
        TTextAlign.Center);
    end;
end;

procedure TMainForm.ViewerPageMouseDown(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; APageIndex: Integer; X, Y: Double; var AHandled: Boolean);
begin
  if Button <> TMouseButton.mbLeft then
    Exit;
  FMoving := StampAt(APageIndex, X, Y);
  if FMoving >= 0 then
  begin
    FGrabX := X - FStamps[FMoving].Left; // keep the grab offset
    FGrabY := Y - FStamps[FMoving].Bottom;
    AHandled := True; // no panning, zoom or annotation tool while moving
  end;
end;

procedure TMainForm.ViewerMouseMove(Sender: TObject; Shift: TShiftState;
  X, Y: Single);
var
  LPage: Integer;
  LX, LY: Double;
  LOnPage: Boolean;
begin
  LOnPage := FViewer.DeviceToPage(X, Y, LPage, LX, LY);
  if LOnPage and (FMoving >= 0) then
    MoveStamp(FMoving, LPage, LX - FGrabX, LY - FGrabY); // may change page
  // the viewer has already set its own cursor, and changes it only when the
  // cursor it wants changes, so set crSizeAll back when leaving the stamps
  if (FMoving >= 0) or (LOnPage and (StampAt(LPage, LX, LY) >= 0)) then
    FViewer.Cursor := crSizeAll
  else if FViewer.Cursor = crSizeAll then
    FViewer.Cursor := crDefault;
end;

procedure TMainForm.ViewerMouseUp(Sender: TObject; Button: TMouseButton;
  Shift: TShiftState; X, Y: Single);
begin
  FMoving := -1;
end;

procedure TMainForm.SignStamp(AIndex: Integer; const AInput, AOutput: string);
begin
  // sgcSign TsgcPAdESSigner: Page is one based, the rectangle in PDF points
  PAdESSigner.VisibleSignature.Enabled := True;
  PAdESSigner.VisibleSignature.Page := FStamps[AIndex].Page + 1;
  PAdESSigner.VisibleSignature.Left := Round(FStamps[AIndex].Left);
  PAdESSigner.VisibleSignature.Bottom := Round(FStamps[AIndex].Bottom);
  PAdESSigner.VisibleSignature.Right := Round(FStamps[AIndex].Right);
  PAdESSigner.VisibleSignature.Top := Round(FStamps[AIndex].Top);
  PAdESSigner.SignPDFFile(AInput, AOutput);
end;
```

A stamp placed by code, like the automatic one in FormCreate, is just another record that the user can then move. TsgcPAdESSigner (sgcSign) takes a one based Page, and Left, Bottom, Right and Top in PDF points, while the page index of the viewer is zero based. To sign a document with several stamps, sign once per stamp and pass the output of each signature as the input of the next. The VCL version of this example is in TsgcPDFViewerControl.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedText: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` | `__property TsgcPDFWideString SelectedText /* read-only */;` |  |
| `HasSelection: Boolean (read-only)` | `Boolean` | `__property bool HasSelection /* read-only */;` |  |
| `SelectedAnnotation: TsgcPDFAnnotation` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation;` |  |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` | Number of pages. |
| `ScrollX: Single (read-only)` | `Single` | `__property float ScrollX /* read-only */;` |  |
| `ScrollY: Single (read-only)` | `Single` | `__property float ScrollY /* read-only */;` |  |
| `ContentWidth: Single (read-only)` | `Single` | `__property float ContentWidth /* read-only */;` |  |
| `ContentHeight: Single (read-only)` | `Single` | `__property float ContentHeight /* read-only */;` |  |
| `FileName: string (read-only)` | `string` | `__property UnicodeString FileName /* read-only */;` |  |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureStart /* read-only */;` |  |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureEnd /* read-only */;` |  |
| `MeasurePageIndex: Integer (read-only)` | `Integer` | `__property int MeasurePageIndex /* read-only */;` |  |
| `SearchResults: Integer (read-only)` | `Integer` | `__property int SearchResults /* read-only */;` |  |
| `SearchIndex: Integer (read-only)` | `Integer` | `__property int SearchIndex /* read-only */;` |  |
| `RendererClass: TsgcPDFRendererFMXClass` | [TsgcPDFRendererFMXClass](../types/TsgcPDFRendererFMXClass.md) | `__property TsgcPDFRendererFMXClass RendererClass;` |  |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` | Shows a TsgcPDFDocument that you own. |
| `PageIndex: Integer` | `Integer` | `__property int PageIndex;` | Current page, zero based. |
| `Zoom: Single` | `Single` | `__property float Zoom;` | Zoom factor, 1 is 100 percent. Setting it switches ZoomMode to fzmCustom. |
| `ZoomMode: TsgcPDFViewerFMXZoomMode` | [TsgcPDFViewerFMXZoomMode](../types/TsgcPDFViewerFMXZoomMode.md) | `__property TsgcPDFViewerFMXZoomMode ZoomMode;` | fzmFitWidth (default), fzmFitPage, fzmFitHeight or fzmCustom. fzmFitHeight makes the whole height of the current page fit the view height. The fit modes are computed again when the viewer is resized. |
| `ViewMode: TsgcPDFViewerFMXViewMode` | [TsgcPDFViewerFMXViewMode](../types/TsgcPDFViewerFMXViewMode.md) | `__property TsgcPDFViewerFMXViewMode ViewMode;` | fvmContinuous (default, all pages one below another), fvmSinglePage or fvmTwoPage. In fvmSinglePage only the current page (PageIndex) is shown: the mouse wheel and Page Up / Page Down at the top or bottom edge of the page, and Left / Right when the whole page width is visible, go to the previous or next page, and NextPage, PrevPage, GotoPage and search switch page. fvmTwoPage shows pages side by side in pairs (1 and 2, 3 and 4, and so on), the first page on the left, and swaps each pair for right to left documents. Changing ViewMode keeps the current page. |
| `ViewRotation: TsgcPDFViewerFMXRotation` | [TsgcPDFViewerFMXRotation](../types/TsgcPDFViewerFMXRotation.md) | `__property TsgcPDFViewerFMXRotation ViewRotation;` | fvr0 (default), fvr90, fvr180 or fvr270: turns the view of every page 90 degrees at a time, clockwise, on top of the page's own /Rotate. The fit zoom modes, scrolling, hit testing, links and annotations follow it. The document is not changed and printing uses the page's own rotation. PageRotation returns the rotation shown. |
| `PageGap: Single` | `Single` | `__property float PageGap;` | Space between pages. |
| `BackgroundColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BackgroundColor;` | Colour around the pages. Default $FF808080. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | Paints the area around the pages, the annotation pop up and the selection with the sgcUI application theme, with the unit sgcUIPDF_Theme in the uses. TsgcPDFCommentsViewFMX has the same property. Default False. See Theme in TsgcPDFViewerControl. |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | `__property TsgcPDFPageBox PageBox;` | The page boundary shown (default ppbCropBox) and the boxes outlined over the pages, as in TsgcPDFViewerControl. See Page Boxes. |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` | `__property TsgcPDFPageBoxes ShowPageBoxes;` | The page boundary shown (default ppbCropBox) and the boxes outlined over the pages, as in TsgcPDFViewerControl. See Page Boxes. |
| `OverprintPreview: Boolean` | `Boolean` | `__property bool OverprintPreview;` | Simulates overprint. Default False. |
| `MediaBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor MediaBoxColor;` | Colours of the box outlines: gray, black, blue, green and red by default. |
| `CropBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor CropBoxColor;` | Colours of the box outlines: gray, black, blue, green and red by default. |
| `BleedBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BleedBoxColor;` | Colours of the box outlines: gray, black, blue, green and red by default. |
| `TrimBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor TrimBoxColor;` | Colours of the box outlines: gray, black, blue, green and red by default. |
| `ArtBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor ArtBoxColor;` | Colours of the box outlines: gray, black, blue, green and red by default. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | `__property TsgcPDFMeasureUnit MeasureUnit;` | A left button drag on a page measures a distance, shown in MeasureUnit (default pmuMillimeters). It takes priority over panning; a click on a link or annotation still activates it. See Viewer Inspection Tools. |
| `MeasureMode: Boolean` | `Boolean` | `__property bool MeasureMode;` | A left button drag on a page measures a distance, shown in MeasureUnit (default pmuMillimeters). It takes priority over panning; a click on a link or annotation still activates it. See Viewer Inspection Tools. |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | `__property TsgcPDFViewerSelectionMode SelectionMode;` | What a drag on a page does. psmText (default) and psmHand pan the pages, because the FireMonkey viewer has no text selection. psmZoom zooms to an area: drag a rectangle over a page to fit it in the control, or click to zoom in one step (1.25 times) keeping the clicked point under the pointer. The rectangle stays on the page where the drag started. Esc, a pinch or a change of SelectionMode during the drag cancels it. For touch devices see Touch, Mouse and Keyboard. The type and its values are the same as for SelectionMode of TsgcPDFViewerControl. |
| `SearchColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor SearchColor;` | Colours of all search matches and of the current match, with alpha. Defaults $60FFFF80 and $80FFA040. |
| `SearchCurrentColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor SearchCurrentColor;` | Colours of all search matches and of the current match, with alpha. Defaults $60FFFF80 and $80FFA040. |
| `SelectionColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor SelectionColor;` |  |
| `TextSelection: Boolean` | `Boolean` | `__property bool TextSelection;` |  |
| `ShowPageBoxHints: Boolean` | `Boolean` | `__property bool ShowPageBoxHints;` | The boxes that contain the cursor, with their size, go to OnPageBoxHint and, from Delphi 10 Seattle, to Hint. Default False. |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` | Number of rendered pages kept in memory. Default 8. |
| `AnnotationEditing: Boolean` | `Boolean` | `__property bool AnnotationEditing;` | Lets the user select, move, resize and delete annotations, edit their text and add new ones. Setting it to False clears the selection and keeps the tool, because the tools also work while AnnotationEditing is False. An open popup is opened again in the new mode. Default False. |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | `__property TsgcPDFViewerAnnotationTool AnnotationTool;` | Tool for the next annotation placed on a page, whether AnnotationEditing is True or False: vatNone (default), vatNote, vatFreeText, vatHighlight, vatUnderline, vatStrikeOut, vatLine, vatArrow, vatSquare, vatCircle, vatInk or vatStamp. |
| `AnnotationAuthor: string` | `string` | `__property UnicodeString AnnotationAuthor;` | Author of the annotations and replies that the user adds. |
| `AnnotationColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor AnnotationColor;` | Colour of new annotations. TAlphaColorRec.Null (default) uses the usual colour of each tool. |
| `AnnotationStampName: string` | `string` | `__property UnicodeString AnnotationStampName;` | Name of the stamp placed by vatStamp. Default Approved. |
| `ShowAnnotationPopups: Boolean` | `Boolean` | `__property bool ShowAnnotationPopups;` | Opens a popup when an annotation with contents or replies is tapped or clicked. Default True. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnDragEnter` |  | `__property OnDragEnter;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnDragLeave` |  | `__property OnDragLeave;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnDragEnd` |  | `__property OnDragEnd;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` | Standard FireMonkey drag and drop and mouse members, published so that the Object Inspector shows them. Point, X and Y are local coordinates of the control, and DeviceToPage converts them to a page index and PDF user space. Keep DragMode dmManual when the viewer is a drop target. See Example: Signature Placement. |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | `__property TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom;` | Fired after the user zooms with SelectionMode psmZoom. ARect is the dragged area in PDF user space, or an empty rectangle at the clicked point for a click. A cancelled drag does not fire it, and neither does ZoomToRect called in code. Use it, for example, to switch back to panning after one zoom. |
| `OnSearchProgress: TsgcPDFViewerSearchProgressEvent` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) | `__property TsgcPDFViewerSearchProgressEvent OnSearchProgress;` | Called for every page while FindText searches. Set ACancel to stop. |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) | `__property TsgcPDFViewerPageMouseDownEvent OnPageMouseDown;` | A mouse button was pressed over a page. X and Y are in PDF user space. Set AHandled to True to take over the press: the viewer skips its own handling (pan, zoom, measure, links, annotation tools and annotation editing) until the button is released. OnMouseMove and OnMouseUp still fire. See Touch, Mouse and Keyboard. |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | `__property TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove;` | Cursor position in PDF user space, the result of a measure drag, and the box hint text, as in TsgcPDFViewerControl. |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) | `__property TsgcPDFViewerPaintPageEvent OnPaintPage;` | Fired for each visible page after the viewer has drawn the page and its overlays (annotations, tool preview), and before the measure line and the zoom rectangle. ARect is the page rectangle in local coordinates of the control. Draw on top of the page, mapping PDF user space to local coordinates with PageToDevice. The canvas state is saved before the event and restored after it. FireMonkey paints MakeScreenshot and PaintTo through Paint, so the event fires there too. |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | `__property TsgcPDFViewerMeasureEvent OnMeasure;` | Cursor position in PDF user space, the result of a measure drag, and the box hint text, as in TsgcPDFViewerControl. |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | `__property TsgcPDFViewerPageBoxHintEvent OnPageBoxHint;` | Cursor position in PDF user space, the result of a measure drag, and the box hint text, as in TsgcPDFViewerControl. |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` | Page, zoom and layer visibility notifications. |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` | Passed to the document that LoadFromFile and LoadFromStream create, see TsgcPDFDocument.OnLoadProgress. Set ACancel to True to stop the load: EAbort is raised and the document shown before stays in the viewer. |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` | Called while a page is rendered for display: APosition drawing operators of ATotal have been executed, about 100 calls per page at most. Set ACancel to True to stop drawing the page; the page is not kept in the page cache and is drawn again on the next paint. |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayerChange;` | Page, zoom and layer visibility notifications. |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` | Page, zoom and layer visibility notifications. |
| `OnLinkClick: TsgcPDFViewerFMXLinkClickEvent` | [TsgcPDFViewerFMXLinkClickEvent](../types/TsgcPDFViewerFMXLinkClickEvent.md) | `__property TsgcPDFViewerFMXLinkClickEvent OnLinkClick;` | A link was tapped or clicked. Links to pages of the document are followed unless AHandled is set. |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | `__property TsgcPDFViewerAnnotationClickEvent OnAnnotationClick;` | An annotation with contents or replies was tapped or clicked. Set AHandled to True to skip the popup. While AnnotationEditing is True, it fires on a double click on any annotation. |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationSelect;` | The selected annotation changed. AAnnotation is nil when the selection was cleared. |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationAdd;` | The user added an annotation with a tool, or a reply in the popup. |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationChange;` | The user moved, resized or edited an annotation. |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | `__property TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete;` | An annotation is about to be deleted with its replies. Set AAllow to False to keep it. |

## Methods

Delphi

```pascal
procedure CMGesture(var EventInfo: TGestureEventInfo);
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
procedure SetScrollPosition(AX, AY: Single);
function GetPageRect(APageIndex: Integer): TRectF;
function DeviceToPage(X, Y: Single; out APageIndex: Integer; out APDFX, APDFY: Double): Boolean;
function PageRotation(APageIndex: Integer): Integer;
function PageToDevice(APageIndex: Integer; APDFX, APDFY: Double): TPointF;
function PointsToUnit(AValue: Double; AUserUnit: Double = 1): Double;
function MeasureUnitName: string;
function PageBoxHint(APageIndex: Integer; X, Y: Double): string;
procedure ClearMeasure;
function CachedPageCount: Integer;
function AnnotationAt(X, Y: Single): TsgcPDFAnnotation;
procedure SelectAnnotation(AAnnotation: TsgcPDFAnnotation);
function DeleteSelectedAnnotation: Boolean;
procedure ShowAnnotationPopup(AAnnotation: TsgcPDFAnnotation);
procedure CloseAnnotationPopup;
procedure GotoAnnotation(AAnnotation: TsgcPDFAnnotation);
procedure AnnotationsChanged;
function FindText(const AText: TsgcPDFWideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean;
function FindNext: Boolean;
function FindPrevious: Boolean;
procedure ClearSearch;
function GetSearchMatch(AIndex: Integer): TsgcPDFViewerSearchMatch;
procedure SelectText(APageIndex, AFirstChar, ACharCount: Integer);
procedure SelectPage(APageIndex: Integer);
procedure SelectAll;
procedure ClearSelection;
procedure CopyToClipboard;
```

C++Builder

```cpp
void __fastcall CMGesture(TGestureEventInfo &EventInfo);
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
void __fastcall SetScrollPosition(float AX, float AY);
TRectF __fastcall GetPageRect(int APageIndex);
bool __fastcall DeviceToPage(float X, float Y, int &APageIndex, double &APDFX, double &APDFY);
int __fastcall PageRotation(int APageIndex);
TPointF __fastcall PageToDevice(int APageIndex, double APDFX, double APDFY);
double __fastcall PointsToUnit(double AValue, double AUserUnit = 1);
UnicodeString __fastcall MeasureUnitName();
UnicodeString __fastcall PageBoxHint(int APageIndex, double X, double Y);
void __fastcall ClearMeasure();
int __fastcall CachedPageCount();
TsgcPDFAnnotation * __fastcall AnnotationAt(float X, float Y);
void __fastcall SelectAnnotation(TsgcPDFAnnotation * AAnnotation);
bool __fastcall DeleteSelectedAnnotation();
void __fastcall ShowAnnotationPopup(TsgcPDFAnnotation * AAnnotation);
void __fastcall CloseAnnotationPopup();
void __fastcall GotoAnnotation(TsgcPDFAnnotation * AAnnotation);
void __fastcall AnnotationsChanged();
bool __fastcall FindText(const TsgcPDFWideString AText, bool ACaseSensitive = False, bool AWholeWord = False, bool ABackward = False);
bool __fastcall FindNext();
bool __fastcall FindPrevious();
void __fastcall ClearSearch();
TsgcPDFViewerSearchMatch __fastcall GetSearchMatch(int AIndex);
void __fastcall SelectText(int APageIndex, int AFirstChar, int ACharCount);
void __fastcall SelectPage(int APageIndex);
void __fastcall SelectAll();
void __fastcall ClearSelection();
void __fastcall CopyToClipboard();
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Opens a PDF file. |
| `GotoPage` | Navigation. |
| `NextPage` | Navigation. |
| `PrevPage` | Navigation. |
| `FirstPage` | Navigation. |
| `LastPage` | Navigation. |
| `ZoomIn` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `ZoomOut` | Zoom. ZoomFitHeight makes the whole height of the current page fit the client height. |
| `Print` | Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves. |
| `RotateLeft` | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| `RotateRight` | Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed. |
| `FindText` | Text search. |
| `FindNext` | Text search. |
| `ClearSearch` | Text search. |

## Method details

### LoadFromFile

Opens a PDF file.

```pascal
procedure LoadFromFile(const AFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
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

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Zoom. ZoomFitHeight makes the whole height of the current page fit the client height.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### Print

Printing. Both show the print dialog; Print prints the chosen page range and PrintPage one page. The number of copies chosen in the dialog is printed by the viewer, collated when asked, also on printers that cannot make copies themselves.

```pascal
procedure Print(AFromPage: Integer = 0; AToPage: Integer = -1; const ATitle: string = '');
```

```cpp
void __fastcall Print(int AFromPage = 0, int AToPage = -1, const UnicodeString ATitle = '');
```

### RotateLeft

Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed.

```pascal
procedure RotateLeft;
```

```cpp
void __fastcall RotateLeft();
```

### RotateRight

Turn the view 90 degrees counterclockwise or clockwise (ViewRotation). The document is not changed.

```pascal
procedure RotateRight;
```

```cpp
void __fastcall RotateRight();
```

### FindText

Text search.

```pascal
function FindText(const AText: TsgcPDFWideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean;
```

```cpp
bool __fastcall FindText(const TsgcPDFWideString AText, bool ACaseSensitive = False, bool AWholeWord = False, bool ABackward = False);
```

### FindNext

Text search.

```pascal
function FindNext: Boolean;
```

```cpp
bool __fastcall FindNext();
```

### ClearSearch

Text search.

```pascal
procedure ClearSearch;
```

```cpp
void __fastcall ClearSearch();
```

