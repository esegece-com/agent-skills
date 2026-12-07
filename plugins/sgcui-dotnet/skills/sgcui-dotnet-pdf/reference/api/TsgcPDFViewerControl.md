# TsgcPDFViewerControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFViewerControl (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFViewerControl** (unit sgcPDF_ViewerVCL) is a VCL control that shows PDF documents inside your forms. Drop it on a form, or create it at runtime, and load a file. Pages are rendered by TsgcPDFRendererGDI in the background into a bounded page cache, so large documents open quickly and scroll smoothly. It is on the **sgcPDF** palette page with the companion controls TsgcPDFThumbnailView, TsgcPDFOutlineView and TsgcPDFCommentsView.

Features: continuous or single page layout, zoom modes, keyboard, mouse wheel and hand tool navigation, text selection and copy, search with highlighting, link navigation, interactive form filling, annotation review and editing, and printing. High DPI aware on Delphi 10.3 and newer.

In .NET, TsgcPDFViewerControl is a Windows Forms control of the **esegece.sgcPDF.WinForms** package, with the same member names. For WPF use TsgcWpfPDFViewer, for Avalonia on Windows, Linux and macOS TsgcAvaloniaPDFViewer.

### Theme

With **UseUITheme** True the viewer takes its chrome colours from the sgcUI application theme: the area around the pages from Background, the annotation pop up and its replies from Surface and Text, the text selection from Selection, and the scroll bars turn dark under a dark theme. The thumbnail view, the outline view and the comments view have the same property for their pane, text, selection and tree colours. The colour properties keep their values and apply again when UseUITheme is False. The pages, the page boxes, the search highlights and the annotation colours are content and do not change. The controls repaint when the application theme, the preset or the accent changes. See Application Theme.

The connection to the theme is the esegece.sgcUICore.sgcPDF package: with it in the application the viewers find the theme by themselves, and sgcUIPDFTheme.Register() connects it explicitly. Without it, UseUITheme changes nothing. TsgcWpfPDFViewer and TsgcAvaloniaPDFViewer have the same property.

```csharp
using esegece.sgcPDF;
using esegece.sgcUICore;

static class ViewerThemeSample
{
    public static void ThemeViewer(TsgcPDFViewerControl aViewer, TsgcPDFThumbnailView aThumbnails)
    {
        // the esegece.sgcUICore.sgcPDF package connects the viewers to the
        // sgcUI theme; Register is optional and runs once
        sgcUIPDFTheme.Register();
        aViewer.UseUITheme = true;
        aThumbnails.UseUITheme = true;
    }
}
```

### Example: Prepress Tools

Show the whole sheet with a magenta trim box and overprint preview, then change a page box in code and lay the pages out again.

```csharp
public void SetupPrepress()
{
  // show the whole sheet, outline the trim box in magenta, simulate overprint
  sgcPDFViewerControl1.PageBox = TsgcPDFPageBox.ppbMediaBox;
  sgcPDFViewerControl1.ShowPageBoxes = TsgcPDFPageBoxes.ppbTrimBox;
  sgcPDFViewerControl1.TrimBoxColor = System.Drawing.Color.Magenta;
  sgcPDFViewerControl1.OverprintPreview = true;
  // the trim box of page 1 was changed in code: lay the pages out again
  sgcPDFViewerControl1.Document.GetPage(0).TrimBox = sgcPDF_Types.sgcPDFRectMM(5, 5, 205, 292);
  sgcPDFViewerControl1.RefreshLayout();
}
```

### Mouse and Keyboard

- Mouse wheel scrolls, Ctrl + wheel zooms.
- Arrow keys, Page Up, Page Down, Space, Home and End scroll and change pages.
- Ctrl+A selects all the text of the document, Ctrl+C and Ctrl+Insert copy the selection.
- Tab moves between form fields while form filling.
- A click on an annotation with contents or replies opens its popup. While AnnotationEditing is True, a click selects an annotation, a drag moves it, the handles resize it, Delete removes it and the arrow keys move it (10 points with Shift).
- Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the annotation popup, clears the selection and cancels the annotation tool.
- OnPageMouseDown fires before the viewer handles a press. Set AHandled to True to handle the press yourself, and the viewer skips selection, panning, tools, links and annotations until the button is released. The MouseMove event is raised after the viewer has set its own cursor, so a handler can change Cursor, for example to Cursors.SizeAll over an object drawn in OnPaintPage.

### Example: Viewer with Thumbnails and Bookmarks

```csharp
public TMainForm()
{
  Width = 1100;
  Height = 800;
  // page thumbnails on the left
  FThumbnails = new TsgcPDFThumbnailView();
  FThumbnails.Parent = this;
  FThumbnails.Dock = DockStyle.Left;
  FThumbnails.Width = 160;
  FThumbnails.ThumbnailWidth = 120;
  // bookmarks (outline) tree on the right
  FOutline = new TsgcPDFOutlineView();
  FOutline.Parent = this;
  FOutline.Dock = DockStyle.Right;
  FOutline.Width = 220;
  // the viewer fills the rest of the form
  FViewer = new TsgcPDFViewerControl();
  FViewer.Parent = this;
  FViewer.Dock = DockStyle.Fill;
  FViewer.BringToFront();
  FViewer.ZoomMode = TsgcPDFViewerZoomMode.zmFitWidth;
  FViewer.ViewMode = TsgcPDFViewerViewMode.pvmContinuous;
  FViewer.OnPageChange = OnPageChangeEvent;
  FViewer.OnLinkClick = OnLinkClickEvent;
  FViewer.OnFieldChange = OnFieldChangeEvent;
  FViewer.OnSearchProgress = OnSearchProgressEvent;
  // link the side panels to the viewer
  FThumbnails.Viewer = FViewer;
  FOutline.Viewer = FViewer;
  FViewer.LoadFromFile("sample.pdf");
}
```

### Example: Search and Copy

```csharp
public void SearchAndCopy()
{
  // every match of the document is highlighted, the first one is shown
  if (FViewer.FindText("invoice", false, true))
  {
    MessageBox.Show(string.Format("{0} matches", FViewer.SearchResults));
    FViewer.FindNext();
  }
  // select the text of the current page and copy it to the clipboard
  FViewer.SelectPage(FViewer.PageIndex);
  if (FViewer.HasSelection)
    FViewer.CopyToClipboard();
}
```

### Example: Printing

```csharp
public void PrintPages()
{
  // pages 1 to 3 (zero based indexes) on the default printer
  FViewer.Print(0, 2, "My document");
}
```

### Example: Print Dialog and Print Preview

```csharp
private void btnPrintClick(object sender, EventArgs e)
{
  // printer, page range (also the current page), copies and collate; false when cancelled
  FViewer.PrintDialog("My document");
}

private void btnPreviewClick(object sender, EventArgs e)
{
  // a PrintDocument of the loaded document for the WinForms print preview
  using (PrintDocument vDoc = FViewer.CreatePrintDocument())
  using (PrintPreviewDialog vPreview = new PrintPreviewDialog())
  {
    vPreview.Document = vDoc;
    vPreview.ShowDialog(this);
  }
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

```csharp
void SetupAnnotations()
{
  FViewer.AnnotationEditing = true;
  FViewer.AnnotationAuthor = "Reviewer";
  // Color.Empty (the default) uses the usual colour of each tool
  FViewer.AnnotationColor = Color.Red;
  FViewer.AnnotationStampName = "Draft";
  FViewer.OnAnnotationSelect = OnAnnotationSelectEvent;
  FViewer.OnAnnotationAdd = OnAnnotationAddEvent;
  FViewer.OnAnnotationChange = OnAnnotationChangeEvent;
  FViewer.OnAnnotationDelete = OnAnnotationDeleteEvent;
  FViewer.OnAnnotationClick = OnAnnotationClickEvent;
}

void NoteButtonClick(object Sender, EventArgs e)
{
  // the next click on a page places a sticky note
  FViewer.AnnotationTool = TsgcPDFViewerAnnotationTool.vatNote;
}

void DeleteButtonClick(object Sender, EventArgs e)
{
  FViewer.DeleteSelectedAnnotation();
}

void SaveButtonClick(object Sender, EventArgs e)
{
  if (FViewer.Document.Annotations.Modified)
    // the original bytes are kept, and so are the signatures of the file
    FViewer.Document.SaveIncremental(Path.ChangeExtension(FViewer.FileName, null) + "_reviewed.pdf");
}

void OnAnnotationSelectEvent(object Sender, TsgcPDFAnnotation AAnnotation)
{
  // AAnnotation is null when the selection is cleared
  DeleteButton.Enabled = AAnnotation != null;
}

void OnAnnotationAddEvent(object Sender, TsgcPDFAnnotation AAnnotation)
{
  StatusLabel.Text = string.Format("{0} added on page {1}", AAnnotation.GetType().Name,
    AAnnotation.PageIndex + 1);
}

void OnAnnotationChangeEvent(object Sender, TsgcPDFAnnotation AAnnotation)
{
  StatusLabel.Text = "Changed: " + AAnnotation.Contents;
}

void OnAnnotationDeleteEvent(object Sender, TsgcPDFAnnotation AAnnotation, ref bool AAllow)
{
  AAllow = MessageBox.Show("Delete this annotation and its replies?", Text, MessageBoxButtons.YesNo,
    MessageBoxIcon.Question) == DialogResult.Yes;
}

void OnAnnotationClickEvent(object Sender, TsgcPDFAnnotation AAnnotation, ref bool AHandled)
{
  // no popup for stamps in this application
  AHandled = AAnnotation is TsgcPDFStampAnnotation;
}
```

### Form Filling

With FormFilling True, clicking a text or choice field opens an editor over the field, and clicking a check box or radio button toggles it. Field values are written into the document (TsgcPDFDocument.AcroForm) and the page is repainted. Handle OnFieldChange to react, and save the document with `Document.SaveToFile` to keep the filled values.

### Custom Renderer

The viewer creates its page renderer from **RendererClass** (`class of TsgcPDFRendererGDI`). Assigning a class frees the current renderer, clears the page cache and repaints the viewer. The new renderer gets PageBox, OverprintPreview and the layer visibility applied again. Assign nil to restore TsgcPDFRendererGDI. The viewer calls the `RenderPage` overload that takes a TsgcPDFPage for every page it draws, so override that overload in your descendant. RendererClass is a public property and does not appear in the Object Inspector.

```csharp
class TMyRenderer : TsgcPDFRendererGDI
{
  public override void RenderPage(IntPtr ADC, TsgcPDFParser AParser,
    TsgcPDFDictionary APageDict, int ARenderWidth, int ARenderHeight,
    int AOffsetX = 0, int AOffsetY = 0)
  {
    base.RenderPage(ADC, AParser, APageDict, ARenderWidth, ARenderHeight,
      AOffsetX, AOffsetY);
    // custom drawing on ADC
  }
}

// plug it into the viewer
FViewer.RendererClass = typeof(TMyRenderer);
```

### Example: Signature Placement

Signature stamps are dragged from a list box onto a page, moved with the mouse, and their page and rectangle are passed to the signer. Each stamp keeps its page and position in PDF user space (points), so it follows zoom, scrolling and page rotation. OnPaintPage draws the stamps, and OnPageMouseDown takes over a press on a stamp to move it. A stamp added by code, for example at a fixed position on the last page, is just another entry that the user can then move. The list box starts the drag with DoDragDrop, and the form constructor sets AllowDrop and assigns the handlers.

```csharp
class Stamp
{
  public int Page;            // zero based, as in the viewer
  public double Left, Bottom; // PDF points
  public string Caption;
}

const int STAMP_W = 200, STAMP_H = 60; // stamp size in PDF points
List<Stamp> FStamps = new List<Stamp>();
int FMoving = -1; // the stamp being moved
double FGrabX, FGrabY;

public TMainForm()
{
  InitializeComponent();
  lstStamps.MouseDown += lstStamps_MouseDown; // drag source: the predefined stamps
  Viewer.AllowDrop = true;
  Viewer.DragOver += Viewer_DragOver;
  Viewer.DragDrop += Viewer_DragDrop;
  Viewer.OnPaintPage = Viewer_PaintPage;
  Viewer.OnPageMouseDown = Viewer_PageMouseDown;
  Viewer.MouseMove += Viewer_MouseMove;
  Viewer.MouseUp += (s, e) => FMoving = -1;
}

void lstStamps_MouseDown(object sender, MouseEventArgs e)
{
  int i = lstStamps.IndexFromPoint(e.Location);
  if (i >= 0)
    lstStamps.DoDragDrop(lstStamps.Items[i].ToString(), DragDropEffects.Copy);
}

void Viewer_DragOver(object sender, DragEventArgs e)
{
  e.Effect = e.Data.GetDataPresent(DataFormats.Text) ? DragDropEffects.Copy : DragDropEffects.None;
}

void Viewer_DragDrop(object sender, DragEventArgs e)
{
  Point p = Viewer.PointToClient(new Point(e.X, e.Y)); // e.X and e.Y are screen coordinates
  if (!Viewer.DeviceToPage(p.X, p.Y, out int page, out double x, out double y))
    return; // dropped between pages
  FStamps.Add(new Stamp { Page = page, Left = x - STAMP_W / 2.0, Bottom = y - STAMP_H / 2.0,
    Caption = (string)e.Data.GetData(DataFormats.Text) }); // centred on the drop point
  Viewer.Invalidate();
}

void Viewer_PaintPage(object Sender, Graphics ACanvas, int APageIndex, TRect ARect)
{
  foreach (Stamp s in FStamps)
    if (s.Page == APageIndex)
    {
      // map two opposite corners and normalise, the page can be rotated
      TPoint p1 = Viewer.PageToDevice(APageIndex, s.Left, s.Bottom);
      TPoint p2 = Viewer.PageToDevice(APageIndex, s.Left + STAMP_W, s.Bottom + STAMP_H);
      int x = Math.Min(p1.X, p2.X), y = Math.Min(p1.Y, p2.Y);
      ACanvas.DrawRectangle(Pens.Blue, x, y, Math.Abs(p2.X - p1.X), Math.Abs(p2.Y - p1.Y));
      ACanvas.DrawString(s.Caption, Font, Brushes.Blue, x + 4, y + 4);
    }
}

void Viewer_PageMouseDown(object Sender, MouseButtons Button, Keys Shift, int APageIndex,
  double X, double Y, ref bool AHandled)
{
  if (Button != MouseButtons.Left)
    return;
  FMoving = FStamps.FindLastIndex(s => s.Page == APageIndex && X >= s.Left &&
    X <= s.Left + STAMP_W && Y >= s.Bottom && Y <= s.Bottom + STAMP_H); // topmost
  if (FMoving >= 0)
  {
    FGrabX = X - FStamps[FMoving].Left; // keep the grab offset
    FGrabY = Y - FStamps[FMoving].Bottom;
    AHandled = true; // no text selection or panning while moving
  }
}

void Viewer_MouseMove(object sender, MouseEventArgs e)
{
  if (FMoving >= 0 && Viewer.DeviceToPage(e.X, e.Y, out int page, out double x, out double y))
  {
    FStamps[FMoving].Page = page; // it can move to another page
    FStamps[FMoving].Left = x - FGrabX;
    FStamps[FMoving].Bottom = y - FGrabY;
    Viewer.Cursor = Cursors.SizeAll; // the viewer has already set its own cursor
    Viewer.Invalidate();
  }
}

PAdESSigner.VisibleSignature.Enabled = true; // sgcSign TsgcPAdESSigner (esegece.sgcSign)
PAdESSigner.VisibleSignature.Page = FStamps[0].Page + 1; // one based
PAdESSigner.VisibleSignature.Left = (int)Math.Round(FStamps[0].Left);
PAdESSigner.VisibleSignature.Bottom = (int)Math.Round(FStamps[0].Bottom);
PAdESSigner.VisibleSignature.Right = PAdESSigner.VisibleSignature.Left + STAMP_W;
PAdESSigner.VisibleSignature.Top = PAdESSigner.VisibleSignature.Bottom + STAMP_H;
PAdESSigner.SignPDFFile("contract.pdf", "signed.pdf");
```

TsgcPAdESSigner (sgcSign) takes a one based Page, and Left, Bottom, Right and Top in PDF points, while the page index of the viewer is zero based. To sign a document with several stamps, sign once per stamp and pass the output of each signature as the input of the next.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` | Author of the annotations and replies that the user adds. |
| `Color AnnotationColor { get; set; }` | `Color` | Colour of new annotations. clDefault (default) uses the usual colour of each tool. |
| `bool AnnotationEditing { get; set; }` | `bool` | Lets the user select, move, resize and delete annotations, edit their text and add new ones. Links are then selected instead of followed. Setting it to False clears the selection and keeps the tool, because the tools also work while AnnotationEditing is False. Default False. |
| `string AnnotationStampName { get; set; }` | `string` | Name of the stamp placed by vatStamp, such as Approved (default), Draft or Confidential. |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | Tool for the next annotation placed on a page, whether AnnotationEditing is True or False: vatNone (default), vatNote, vatFreeText, vatHighlight, vatUnderline, vatStrikeOut, vatLine, vatArrow, vatSquare, vatCircle, vatInk or vatStamp. |
| `Color ArtBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. In .NET they are System.Drawing.Color values, defaults Gray, Black, Blue, Green and Red. |
| `Color BackgroundColor { get; set; }` | `Color` | Colour around the pages. Default clAppWorkSpace. |
| `Color BleedBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. In .NET they are System.Drawing.Color values, defaults Gray, Black, Blue, Green and Red. |
| `int CacheSize { get; set; }` | `int` | Number of rendered pages kept in memory. Default 12. |
| `Color CropBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. In .NET they are System.Drawing.Color values, defaults Gray, Black, Blue, Green and Red. |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` | Shows a TsgcPDFDocument that you own. Leave it empty to let the control load files itself. |
| `int DocumentHeight { get; }` | `int` | |
| `int DocumentWidth { get; }` | `int` | |
| `Control Editor { get; }` | `Control` | |
| `string FileName { get; set; }` | `string` | Loads a file (also at design time). |
| `bool FormFilling { get; set; }` | `bool` | Lets the user fill text fields, check boxes, radio buttons, list boxes and combo boxes. Default True. |
| `bool HasSelection { get; }` | `bool` | |
| `TsgcPDFMeasurePoint MeasureEnd { get; }` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `bool MeasureMode { get; set; }` | `bool` | A left button drag on a page measures a distance. Default False. See Viewer Inspection Tools. |
| `int MeasurePageIndex { get; }` | `int` | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `TsgcPDFMeasurePoint MeasureStart { get; }` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | Read only. The last measurement in PDF user space; MeasurePageIndex is -1 when there is none. |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | Unit of the measure tool and the box hints: pmuPoints, pmuMillimeters (default), pmuCentimeters or pmuInches. |
| `Color MediaBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. In .NET they are System.Drawing.Color values, defaults Gray, Black, Blue, Green and Red. |
| `TsgcPDFViewerAnnotationEvent OnAnnotationAdd { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The user added an annotation with a tool, or a reply in the popup. |
| `TsgcPDFViewerAnnotationEvent OnAnnotationChange { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The user moved, resized or edited an annotation. |
| `TsgcPDFViewerAnnotationClickEvent OnAnnotationClick { get; set; }` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | An annotation with contents or replies was clicked. Set AHandled to True to skip the popup. While AnnotationEditing is True, it fires on a double click on any annotation. |
| `TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete { get; set; }` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | An annotation is about to be deleted with its replies. Set AAllow to False to keep it. |
| `TsgcPDFViewerAnnotationEvent OnAnnotationSelect { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The selected annotation changed. AAnnotation is nil when the selection was cleared. |
| `TsgcPDFViewerFieldChangeEvent OnFieldChange { get; set; }` | [TsgcPDFViewerFieldChangeEvent](../types/TsgcPDFViewerFieldChangeEvent.md) | The user changed the value of a form field. |
| `TNotifyEvent OnLayerChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | |
| `TsgcPDFViewerLinkClickEvent OnLinkClick { get; set; }` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) | A link was clicked. AURI is empty for a link to a page of the document. Set AHandled to True to cancel the default action. |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | Passed to the document that LoadFromFile and LoadFromStream create, see TsgcPDFDocument.OnLoadProgress. Set ACancel to True to stop the load: EAbort is raised and the document shown before stays in the viewer. |
| `TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom { get; set; }` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | Fired after the user zooms with SelectionMode psmZoom, after OnZoomChange. ARect is the dragged area in PDF user space, or an empty rectangle at the clicked point for a click. Not fired by ZoomToRect. Use it, for example, to switch back to the previous tool. |
| `TsgcPDFViewerMeasureEvent OnMeasure { get; set; }` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | A measure drag finished. ADistance is in real points (1/72 inch), /UserUnit applied. |
| `TsgcPDFViewerPageBoxHintEvent OnPageBoxHint { get; set; }` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | The box hint under the cursor changed. Empty when the cursor left the pages. |
| `TNotifyEvent OnPageChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The current page changed. |
| `TsgcPDFViewerPageMouseDownEvent OnPageMouseDown { get; set; }` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) | A mouse button was pressed over a page. X and Y are in PDF user space. Set AHandled to True to take over the press: the viewer skips its own handling (selection, pan, zoom, measure, links, annotations and form fields) until the button is released. The MouseMove and MouseUp events still fire. |
| `TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove { get; set; }` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | The cursor moved over a page. X and Y are in PDF user space. |
| `TsgcPDFViewerPaintPageEvent OnPaintPage { get; set; }` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) | A page was painted on screen. Not fired when printing or rendering to a bitmap. ACanvas is the paint canvas (the Graphics of the back buffer) and ARect the page rectangle in client coordinates. Draw on top of the page, mapping PDF user space to client coordinates with PageToDevice. The viewer calls Graphics.Save before the event and Graphics.Restore after it. |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | Called while a page is rendered on screen or by RenderPageToBitmap: APosition drawing operators of ATotal have been executed, about 100 calls per page at most. Not called for printing or thumbnails. Set ACancel to True to stop drawing the page; the page is not kept in the page cache and is drawn again on the next paint. |
| `TsgcPDFViewerSearchProgressEvent OnSearchProgress { get; set; }` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) | Called for every page while FindText searches. Set ACancel to stop. |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The zoom changed. |
| `bool OpenLinksInBrowser { get; set; }` | `bool` | Opens http, https and mailto links with the default application. Default False. |
| `bool OverprintPreview { get; set; }` | `bool` | Simulates overprint like the Overprint Preview of Acrobat. Default False. |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | The page boundary shown. ppbCropBox (default) is the visible region; ppbMediaBox, ppbBleedBox, ppbTrimBox or ppbArtBox show that box instead. See Page Boxes. |
| `int PageCount { get; }` | `int` | |
| `int PageGap { get; set; }` | `int` | Space between pages in pixels. Default 10. |
| `int PageIndex { get; set; }` | `int` | Current page, zero based. |
| `Type RendererClass { get; set; }` | `Type` | Public property, not published. The class of the page renderer. Default TsgcPDFRendererGDI; nil restores the default. See Custom Renderer. |
| `double Scale { get; }` | `double` | |
| `int ScrollX { get; }` | `int` | |
| `int ScrollY { get; }` | `int` | |
| `Color SearchColor { get; set; }` | `Color` | Colours of the text selection, of all search matches and of the current match. |
| `Color SearchCurrentColor { get; set; }` | `Color` | Colours of the text selection, of all search matches and of the current match. |
| `int SearchIndex { get; }` | `int` | |
| `int SearchResults { get; }` | `int` | |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `string SelectedText { get; }` | `string` | |
| `Color SelectionColor { get; set; }` | `Color` | Colours of the text selection, of all search matches and of the current match. |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | psmText (default) selects text with the mouse, psmHand drags the pages, psmZoom zooms to an area: drag a rectangle over a page to fit it in the viewer, or click to zoom in one step around the clicked point. Escape cancels the drag. |
| `bool ShowAnnotationPopups { get; set; }` | `bool` | Opens a popup when an annotation with contents or replies is clicked. Default True. |
| `bool ShowPageBoxHints { get; set; }` | `bool` | The hint over a page lists the boxes that contain the cursor with their size. Default False. In .NET the hint is a tooltip shown below the cursor. |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](../types/TsgcPDFPageBoxes.md) | Outlines the boxes of the set over the pages, only those the page defines. Default [] (TsgcPDFPageBoxes.None in .NET, a [Flags] enum). |
| `bool ShowPageShadow { get; set; }` | `bool` | Draws a shadow under every page. Default True. |
| `Color TrimBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults clGray, clBlack, clBlue, clGreen and clRed. In .NET they are System.Drawing.Color values, defaults Gray, Black, Blue, Green and Red. |
| `bool UseUITheme { get; set; }` | `bool` | Paints the chrome of the viewer with the sgcUI application theme instead of its own colour properties. Default False. See Theme below. |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) | pvmContinuous (default, all pages one below another), pvmSinglePage or pvmTwoPage. pvmTwoPage shows facing pages side by side (1 and 2, 3 and 4, and so on) scrolled continuously; the spreads read right to left when the document has /ViewerPreferences /Direction /R2L or the control is right to left. |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) | pvr0 (default), pvr90, pvr180 or pvr270: turns the view of every page 90 degrees at a time, clockwise, on top of the page's own /Rotate. The fit zoom modes, scrolling, the thumbnails, text selection, links, annotations and form fields follow it. The document is not changed and printing uses the page's own rotation. PageRotation returns the rotation shown. |
| `double Zoom { get; set; }` | `double` | Zoom in percent. Setting it switches ZoomMode to zmCustom. |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) | zmFitWidth (default), zmFitPage, zmActualSize, zmFitHeight or zmCustom. zmFitHeight makes the whole height of the current page fit the view height. The fit modes are computed again when the viewer is resized. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | The topmost annotation at a client point, nil when there is none. Replies, popups, form widgets and hidden annotations are skipped, and links are only returned while AnnotationEditing is True. |
| `void AnnotationsChanged()` | `void` | Call it after changing Document.Annotations in code. The viewer repaints and drops the selection or popup of a removed annotation. |
| `int CachedPageCount()` | `int` | Page cache control. |
| `void ClearCache()` | `void` | Page cache control. |
| `void ClearMeasure()` | `void` | Removes the measurement shown. |
| `void ClearSearch()` | `void` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `void ClearSelection()` | `void` | Text selection. SelectedText and HasSelection read the selection. |
| `void Close()` | `void` | Open and close documents. |
| `void CloseAnnotationPopup()` | `void` | Open the popup of an annotation from code, and close it. |
| `void CopyToClipboard()` | `void` | Text selection. SelectedText and HasSelection read the selection. |
| `PrintDocument CreatePrintDocument()` | `PrintDocument` | Returns a new System.Drawing.Printing.PrintDocument of the loaded document, for your own PrintDialog or PrintPreviewDialog, like CreatePrintDocument of PdfiumViewer. Every print reads its PrinterSettings: all pages, some pages (FromPage to ToPage, one based) or the current page, copies and collate. A print preview shows each page once. The caller disposes the document. |
| `bool DeleteSelectedAnnotation()` | `bool` | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` | Convert between client pixels and PDF user space. |
| `void EditWidget(TsgcPDFViewerWidget AWidget)` | `void` | Access the form field widgets and start editing one. |
| `bool FindNext()` | `bool` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `bool FindPrevious()` | `bool` | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` | Finds and highlights every match in the document and scrolls to the first one. |
| `void FirstPage()` | `void` | Navigation. |
| `void GetLayers(TsgcStringList AList)` | `void` | |
| `TRect GetPageRect(int APageIndex)` | [TRect](../types/TRect.md) | Convert between client pixels and PDF user space. |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](../types/TsgcPDFViewerSearchMatch.md) | Move between matches. SearchResults is the number of matches and SearchIndex the current one. |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](../types/TsgcPDFViewerWidget.md) | Access the form field widgets and start editing one. |
| `void GotoAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` | Scrolls the annotation into view. While AnnotationEditing is True it is also selected. |
| `void GotoPage(int APageIndex)` | `void` | Navigation. |
| `void LastPage()` | `void` | Navigation. |
| `bool LayerVisible(int AObjectNumber)` | `bool` | |
| `bool LayerVisible(string AName)` | `bool` | |
| `void LoadFromFile(string AFileName)` | `void` | Open and close documents. |
| `void LoadFromStream(Stream AStream)` | `void` | Open and close documents. |
| `string MeasureUnitName()` | `string` | Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in). |
| `void NextPage()` | `void` | Navigation. |
| `string PageBoxHint(int APageIndex, double X, double Y)` | `string` | The boxes of a page that contain a PDF point, with their size in MeasureUnit. |
| `int PageRotation(int APageIndex)` | `int` | Convert between client pixels and PDF user space. |
| `TsgcPDFTextExtractor PageText(int APageIndex)` | `TsgcPDFTextExtractor` | Text of a page with character positions (owned by the viewer). |
| `TPoint PageToDevice(int APageIndex, double APDFX, double APDFY)` | [TPoint](../types/TPoint.md) | Convert between client pixels and PDF user space. |
| `double PointsToUnit(double AValue, double AUserUnit)` | `double` | Convert a length to MeasureUnit, and return its abbreviation (pt, mm, cm or in). |
| `void PrevPage()` | `void` | Navigation. |
| `void Print(int AFromPage, int AToPage, string ATitle)` | `void` | Prints a page range (zero based, -1 is the last page) on the current printer, with annotations in print mode. |
| `bool PrintDialog(string ATitle)` | `bool` | Shows the print dialog (printer, all pages or a page range with the current page preset, copies, collate) and prints the chosen pages, every page with its own rotation (not ViewRotation) and fitted to the paper, with annotations in print mode. The copies are sent by the viewer, collated when asked, so every printer gives the same result. Returns False when the dialog is cancelled or no document is loaded. In .NET the dialog also offers the current page. Override the protected InitPrintDialog to change the dialog setup, ExecutePrintDialog to replace the dialog, or DoPrint(AFromPage, AToPage, ACopies, ACollate, ATitle) to change the print job. |
| `void RefreshLayout()` | `void` | Reads the page geometry again and lays the pages out, keeping the current page. Call it after changing Rotate, a page box or UserUnit of a loaded page, or after adding pages. |
| `void RenderPageToBitmap(int APageIndex, ref Bitmap ABitmap, double AZoomPercent, int ADPI)` | `void` | Renders a page into a VCL bitmap. |
| `void RenderVisiblePages()` | `void` | Page cache control. |
| `void RotateLeft()` | `void` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `void RotateRight()` | `void` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `void SelectAll()` | `void` | Text selection. SelectedText and HasSelection read the selection. |
| `void SelectAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` | The selected annotation. SelectAnnotation(nil) clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is True, fires OnAnnotationDelete and returns True when the annotation was deleted. |
| `void SelectPage(int APageIndex)` | `void` | Text selection. SelectedText and HasSelection read the selection. |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` | Text selection. SelectedText and HasSelection read the selection. |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` | |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` | |
| `void ShowAnnotationPopup(TsgcPDFAnnotation AAnnotation)` | `void` | Open the popup of an annotation from code, and close it. |
| `int WidgetCount()` | `int` | Access the form field widgets and start editing one. |
| `void ZoomIn()` | `void` | Change the zoom by one step. |
| `void ZoomOut()` | `void` | Change the zoom by one step. |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` | Sets the zoom so that the area ARect of the page (PDF user space) fits the client area, and scrolls so that the area is centered. ZoomMode becomes zmCustom. |

