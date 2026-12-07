# TsgcAvaloniaPDFViewer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia
delphi: TsgcPDFViewerFMX (unit sgcPDF_ViewerFMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcAvaloniaPDFViewer** is an Avalonia control (namespace esegece.sgcPDF) that shows PDF documents on Windows, Linux and macOS. It is in the **esegece.sgcPDF.Avalonia** NuGet package (**esegece.sgcPDF.Avalonia.Community** for the Community edition), for .NET 8, 9 and 10, and needs Avalonia 12.0.0 or newer. Its companions are **TsgcAvaloniaPDFThumbnailView** and **TsgcAvaloniaPDFOutlineView**. The pages are rendered by TsgcPDFRendererRaster through the platform neutral TsgcPDFViewCore, on a background thread that owns its own copy of the document.

It has the viewing features of the WinForms TsgcPDFViewerControl: continuous, single page and two page views, zoom modes, Ctrl + wheel and pinch zoom, marquee zoom, hand tool, text selection and copy, search with highlights and progress, link and bookmark navigation, layers, annotations and form fields displayed, page boxes, box hints, a measure tool, overprint preview, and load and render progress with cancel. It also edits annotations and fills forms like the WinForms viewer, see Annotation Editing and Form Filling. Printing is not available, because Avalonia has no printing API.

### Installation and XAML Namespace

Declare `xmlns:sgc="https://www.esegece.com/sgcui"` to use the controls in XAML. `xmlns:pdf="using:esegece.sgcPDF"` reaches the types of the library too.

### Fonts on Linux and macOS

Text in fonts that are not embedded in the PDF is drawn with the TrueType fonts of the operating system. On a Linux machine without TrueType fonts such text cannot be drawn with the right glyphs: install a font package (for example `fonts-liberation`), or ship fonts with the application and register their folder with `sgcPDF_Renderer_Raster.sgcPDFRasterAddFontDirectory` before loading documents. No fonts are bundled with sgcPDF.

### Pointer, Touch and Keyboard

- Mouse wheel scrolls, a horizontal wheel scrolls sideways, Ctrl + wheel zooms around the pointer.
- A pinch on a touch screen or a touchpad zooms around the pinch centre. A press that becomes a pinch is cancelled, so it does not follow a link or start a selection.
- Arrow keys, Page Up, Page Down, Home and End scroll and change pages. Ctrl+C and Ctrl+Insert copy the selection, Ctrl+A selects the text of the current page, Esc clears the selection or cancels a marquee or measure drag. On macOS the Command key works as Ctrl.
- A double click selects a word, a triple click a line. A click on a link follows it in every SelectionMode.
- The clipboard and the opening of links (OpenLinksInBrowser) go through the TopLevel of the window.
- OnPageMouseDown fires before the viewer handles a press over a page. When the handler sets AHandled to true, the viewer skips selection, panning, zoom, measure and links, and for the left button captures the pointer until the button is released or the capture is lost. The routed PointerPressed, PointerMoved and PointerReleased events still reach your handlers, and the press bubbles on to the parent elements unless a PointerPressed handler sets e.Handled.
- A PointerMoved handler of the viewer runs after the viewer has set its own cursor, so it can set Cursor, for example to a SizeAll cursor over an object drawn in OnPaintPage. The viewer sets Cursor only when its own cursor type changes, so a handler that sets the cursor must also set it back.
- e.GetPosition(Viewer) returns device independent units, while DeviceToPage and PageToDevice work in device pixels of the viewport and do not apply right to left mirroring. Multiply the position by TopLevel.GetTopLevel(Viewer).RenderScaling and round down before calling DeviceToPage. OnPaintPage draws in the same device pixels, so the points of PageToDevice need no conversion there.
- While AnnotationEditing is true, a click selects an annotation, a drag moves it, the handles resize it, Delete removes it and the arrow keys move it by 1 point, or by 10 points with Shift. Esc during a tool, move or resize drag cancels only that drag. Otherwise it closes the popup, clears the selection and sets AnnotationTool to vatNone.
- While FormFilling is true, Tab and Shift+Tab move between the form fields in tab order, and Space toggles the focused check box or radio button. In a field editor, Enter commits a single line text field, Esc closes the editor and keeps the old value, and Tab commits and moves to the next field.

### Thumbnail and Outline Views

| Member | Description |
| --- | --- |
| TsgcAvaloniaPDFThumbnailView.Viewer: TsgcAvaloniaPDFViewer | The viewer to follow. A column of page thumbnails, rendered in the background and cached. A click goes to the page, the current page is highlighted and kept visible. |
| ThumbnailWidth: int | Width of a thumbnail in device independent pixels. Default 120. |
| SelectionBrush, SelectionTextBrush: IBrush; SelectionFill: bool; SelectionBorderWidth: double | Highlight of the current page. Defaults #0078D7, White, true and 2. |
| Background, Foreground: IBrush | Defaults #F0F0F0 and Black. |
| GetItemRect(int): Rect, ItemAtPos(Point): int, CachedThumbnailCount() | Layout of the thumbnails in device independent pixels, and cache size. |
| TsgcAvaloniaPDFOutlineView.Viewer: TsgcAvaloniaPDFViewer | A TreeView with the bookmarks (outlines) of the document. Selecting an item goes to its destination. Each TreeViewItem has the bookmark title as Header and the TsgcPDFBookmarkItem as Tag. |
| RebuildOutline(), NavigateToItem(TreeViewItem) | Reload the tree, go to the destination of an item. |

### Lifetime, Threading and Layout Direction

- Source and Document can be set in XAML before the control is shown. When the control is detached from the visual tree the render thread is stopped. When it is attached again, the same file, bytes or document is opened again at the same page.
- Events are raised on the UI thread. The control follows the render scaling of its window.
- FlowDirection RightToLeft places the pages from the right and puts the vertical scroll bar on the left, like the WinForms viewer with RightToLeft. The page content is never mirrored.

### Annotation Editing and Form Filling

The viewer edits annotations and fills forms as the WinForms TsgcPDFViewerControl does, with the same property, method and event names. The logic is in the shared TsgcPDFViewCore. The viewer draws the selection handles and the tool previews, and shows native Avalonia controls for the editors (TextBox, ComboBox and ListBox) and for the note popup. Annotation editing and form filling are available in the Registered and in the Community edition.

- With AnnotationEditing true the user selects, moves, resizes and deletes annotations, and edits the note of an annotation in its popup. The Reply box of the popup adds a reply written by AnnotationAuthor.
- Set AnnotationTool to place one new annotation: a click on a page places a note or a stamp, a drag draws a FreeText box, a line, an arrow, a rectangle, an ellipse or an ink stroke, and a drag over text adds a highlight, underline or strike out. The annotation gets AnnotationAuthor and AnnotationColor, OnAnnotationAdd fires and the tool goes back to vatNone. See the tool table of TsgcPDFViewerControl.
- With FormFilling true (the default) a click on a text field opens a TextBox over it, a click on a combo or list field a ComboBox or a ListBox with its options, and a click on a check box or a radio button toggles it. The value is written into the AcroForm of the document, the page is repainted and OnFieldChange fires.

The viewer changes the document in memory only. A document loaded by the viewer (Source, LoadFromFile, LoadFromStream, LoadFromBytes) is owned by the core, so save it with `Viewer.Core.Document.SaveToFile`, or `Viewer.Core.Document.SaveIncremental` to keep existing signatures valid. The Document property only returns a document that you assigned to it. `Core.Document.Annotations.Modified` tells whether annotations were changed. See Annotations and Forms.

### Example: Code Behind

```csharp
public ViewerWindow()
{
  InitializeComponent();
  // Linux and macOS without TrueType fonts: fonts shipped with the application
  sgcPDF_Renderer_Raster.sgcPDFRasterAddFontDirectory(
    Path.Combine(AppContext.BaseDirectory, "fonts"));
  Viewer.OnPageChange += OnPageChangeEvent;
  Viewer.OnMeasure += DoMeasure;
  Viewer.MeasureUnit = TsgcPDFMeasureUnit.pmuMillimeters;
  Viewer.TrimBoxColor = Colors.Magenta;
  Viewer.LoadFromFile("sample.pdf");
}

void OnPageChangeEvent(object Sender)
{
  Status.Text = string.Format("Page {0} of {1}, zoom {2:F0}%",
    Viewer.PageIndex + 1, Viewer.PageCount, Viewer.Zoom);
}

void DoMeasure(object Sender, int APageIndex, double AStartX, double AStartY,
  double AEndX, double AEndY, double ADistance)
{
  // ADistance is in real points (1/72 inch), /UserUnit applied
  Status.Text = string.Format("Distance {0:F2} mm", sgcPDF_Types.sgcPDFPointsToMM(ADistance));
}

void MeasureButtonClick(object Sender, Avalonia.Interactivity.RoutedEventArgs E)
{
  Viewer.MeasureMode = !Viewer.MeasureMode;
}
```

### Example: Annotations and Forms

Viewer is the viewer of the window and Status a TextBlock. The buttons of the window call SquareButtonClick, DeleteButtonClick and FirstFieldButtonClick. The colour is an Avalonia.Media.Color.

```csharp
readonly TsgcAvaloniaPDFViewer Viewer = new TsgcAvaloniaPDFViewer();
readonly TextBlock Status = new TextBlock();

public void SetupEditing()
{
  // form filling is on by default: a click on a field opens its editor
  Viewer.FormFilling = true;
  // select, move, resize and delete annotations, edit their notes
  Viewer.AnnotationEditing = true;
  Viewer.AnnotationAuthor = "Reviewer";
  // Colors.Transparent (the default) uses the usual colour of each tool
  Viewer.AnnotationColor = Colors.Red;
  Viewer.AnnotationStampName = "Draft";
  Viewer.OnAnnotationAdd += OnAnnotationAddEvent;
  Viewer.OnAnnotationDelete += OnAnnotationDeleteEvent;
  Viewer.OnFieldChange += OnFieldChangeEvent;
  Viewer.LoadFromFile("form.pdf");
}

public void SquareButtonClick(object sender, RoutedEventArgs e)
{
  // the next drag on a page draws a rectangle, then the tool goes back to vatNone
  Viewer.AnnotationTool = TsgcPDFViewerAnnotationTool.vatSquare;
}

public void DeleteButtonClick(object sender, RoutedEventArgs e)
{
  Viewer.DeleteSelectedAnnotation();
}

public void FirstFieldButtonClick(object sender, RoutedEventArgs e)
{
  // the first field in tab order, activated as a click does
  TsgcPDFViewerWidget vWidget = Viewer.GetWidget(0);
  if (vWidget != null)
    Viewer.EditWidget(vWidget);
}

public void Save(string AFileName)
{
  // the viewer loaded the file, so the document is Core.Document
  Viewer.Core.Document.SaveToFile(AFileName);
}

void OnAnnotationAddEvent(object Sender, TsgcPDFAnnotation AAnnotation)
{
  Status.Text = string.Format("{0} added on page {1}", AAnnotation.GetType().Name,
    AAnnotation.PageIndex + 1);
}

void OnAnnotationDeleteEvent(object Sender, TsgcPDFAnnotation AAnnotation, ref bool AAllow)
{
  // stamps cannot be deleted in this application
  AAllow = !(AAnnotation is TsgcPDFStampAnnotation);
}

void OnFieldChangeEvent(object Sender, TsgcPDFFormField AField)
{
  Status.Text = AField.FieldName + " = " + AField.Value;
}
```

### Example: Signature Placement

Signature stamps are dragged from a ListBox onto a page, moved with the mouse, and their page and rectangle are passed to the signer. lstStamps is a ListBox whose items are the stamp names. Each stamp keeps its page and its rectangle in PDF user space (points), so it follows zoom, scrolling and page rotation. ToPage converts the position of a drag or pointer event from device independent units to the device pixels that DeviceToPage takes. OnPaintPage draws the stamps at the points of PageToDevice, and OnPageMouseDown takes over a press on a stamp to move it.

```csharp
class TStamp
{
  public int Page;                        // zero based, as in the viewer
  public double Left, Bottom, Right, Top; // PDF points
  public string Caption;
}

const double StampW = 200, StampH = 60;
readonly List<TStamp> FStamps = new List<TStamp>();
TStamp FMoving;
double FGrabX, FGrabY;
static readonly IPen StampPen = new Pen(Brushes.Blue, 2);
static readonly IBrush StampFill = new SolidColorBrush(Color.FromArgb(40, 0, 0, 255));
static readonly Cursor SizeAllCursor = new Cursor(StandardCursorType.SizeAll);
Cursor FViewerCursor;

public void SetupStamps()
{
  // drag source: the selected stamp name; the ListBox handles the press, so handledEventsToo
  lstStamps.AddHandler(InputElement.PointerPressedEvent, async (s, e) =>
  {
    if (e.GetCurrentPoint(lstStamps).Properties.IsLeftButtonPressed && (lstStamps.SelectedItem is string))
    {
      DataObject vData = new DataObject();
      vData.Set(DataFormats.Text, lstStamps.SelectedItem);
      await DragDrop.DoDragDrop(e, vData, DragDropEffects.Copy);
    }
  }, RoutingStrategies.Bubble, true);
  DragDrop.SetAllowDrop(Viewer, true);
  Viewer.AddHandler(DragDrop.DragOverEvent, DoDragOver);
  Viewer.AddHandler(DragDrop.DropEvent, DoDrop);
  Viewer.OnPaintPage += DoPaintPage;
  Viewer.OnPageMouseDown += DoPageMouseDown;
  Viewer.PointerMoved += DoPointerMoved;
  Viewer.PointerReleased += (s, e) => FMoving = null;
  Viewer.PointerCaptureLost += (s, e) => FMoving = null;
  Viewer.LoadFromFile("contract.pdf");
  // automatic positioning: bottom right of the last page, the user can move it
  AddStamp(Viewer.PageCount - 1, 450, 80, "Signature");
}

// e.GetPosition is in device independent units, DeviceToPage takes device pixels
bool ToPage(Point APos, out int APage, out double X, out double Y)
{
  double vScale = TopLevel.GetTopLevel(Viewer).RenderScaling;
  return Viewer.DeviceToPage((int)Math.Floor(APos.X * vScale), (int)Math.Floor(APos.Y * vScale),
    out APage, out X, out Y);
}

void AddStamp(int APage, double X, double Y, string ACaption)
{
  TStamp vStamp = new TStamp { Caption = ACaption };
  FStamps.Add(vStamp);
  MoveStamp(vStamp, APage, X - StampW / 2, Y - StampH / 2); // centred
}

void MoveStamp(TStamp AStamp, int APage, double ALeft, double ABottom)
{
  AStamp.Page = APage;
  AStamp.Left = ALeft;
  AStamp.Bottom = ABottom;
  AStamp.Right = ALeft + StampW;
  AStamp.Top = ABottom + StampH;
  Viewer.InvalidateVisual();
}

TStamp StampAt(int APage, double X, double Y)
{
  for (int i = FStamps.Count - 1; i >= 0; i--) // the last one added is on top
  {
    TStamp s = FStamps[i];
    if ((s.Page == APage) && (X >= s.Left) && (X <= s.Right) && (Y >= s.Bottom) && (Y <= s.Top))
      return s;
  }
  return null;
}

void DoDragOver(object sender, DragEventArgs e)
{
  int page; double x, y;
  bool vOver = e.Data.Contains(DataFormats.Text) &&
    ToPage(e.GetPosition(Viewer), out page, out x, out y); // over a page only
  e.DragEffects = vOver ? DragDropEffects.Copy : DragDropEffects.None;
}

void DoDrop(object sender, DragEventArgs e)
{
  int page; double x, y;
  if (e.Data.Contains(DataFormats.Text) && ToPage(e.GetPosition(Viewer), out page, out x, out y))
    AddStamp(page, x, y, (string)e.Data.Get(DataFormats.Text));
}

void DoPaintPage(object Sender, DrawingContext AContext, int APageIndex, Rect ARect)
{
  // AContext draws in device pixels here, the units of PageToDevice
  foreach (TStamp s in FStamps)
    if (s.Page == APageIndex)
    {
      int x1, y1, x2, y2;
      Viewer.PageToDevice(APageIndex, s.Left, s.Bottom, out x1, out y1);
      Viewer.PageToDevice(APageIndex, s.Right, s.Top, out x2, out y2);
      // normalise the two corners, the page can be rotated
      Rect r = new Rect(Math.Min(x1, x2), Math.Min(y1, y2), Math.Abs(x2 - x1), Math.Abs(y2 - y1));
      AContext.DrawRectangle(StampFill, StampPen, r);
      AContext.DrawText(new FormattedText(s.Caption, CultureInfo.CurrentCulture, FlowDirection.LeftToRight,
        new Typeface(FontFamily.Default), 16, Brushes.Blue), new Point(r.X + 4, r.Y + 4));
    }
}

void DoPageMouseDown(object Sender, TsgcPDFViewMouseButton AButton, TsgcPDFViewShiftState AShift,
  int APageIndex, double X, double Y, ref bool AHandled)
{
  if (AButton != TsgcPDFViewMouseButton.vmbLeft)
    return;
  FMoving = StampAt(APageIndex, X, Y);
  if (FMoving != null)
  {
    FGrabX = X - FMoving.Left; // keep the grab offset
    FGrabY = Y - FMoving.Bottom;
    AHandled = true; // no selection or panning, the viewer captures the pointer
  }
}

void DoPointerMoved(object sender, PointerEventArgs e)
{
  int page; double x, y;
  bool vOnPage = ToPage(e.GetPosition(Viewer), out page, out x, out y);
  if (vOnPage && (FMoving != null))
    MoveStamp(FMoving, page, x - FGrabX, y - FGrabY); // may change page
  // the viewer has already set its own cursor, and changes it only when its cursor
  // type changes, so keep the cursor of the viewer and set it back when leaving
  if ((FMoving != null) || (vOnPage && (StampAt(page, x, y) != null)))
  {
    if (Viewer.Cursor != SizeAllCursor)
      FViewerCursor = Viewer.Cursor;
    Viewer.Cursor = SizeAllCursor;
  }
  else if (Viewer.Cursor == SizeAllCursor)
    Viewer.Cursor = FViewerCursor;
}

void SignStamp(TStamp AStamp, string AInput, string AOutput)
{
  // sgcSign TsgcPAdESSigner: Page is one based, the rectangle in PDF points
  PAdESSigner.VisibleSignature.Enabled = true;
  PAdESSigner.VisibleSignature.Page = AStamp.Page + 1;
  PAdESSigner.VisibleSignature.Left = (int)Math.Round(AStamp.Left);
  PAdESSigner.VisibleSignature.Bottom = (int)Math.Round(AStamp.Bottom);
  PAdESSigner.VisibleSignature.Right = (int)Math.Round(AStamp.Right);
  PAdESSigner.VisibleSignature.Top = (int)Math.Round(AStamp.Top);
  PAdESSigner.SignPDFFile(AInput, AOutput);
}
```

A stamp placed by code, like the automatic one in SetupStamps, is just another item that the user can then move. TsgcPAdESSigner (sgcSign) takes a one based Page, and Left, Bottom, Right and Top in PDF points, while the page index of the viewer is zero based. To sign a document with several stamps, sign once per stamp and pass the output of each signature as the input of the next.

### Demo

**demos\PDF\PDFViewerAvalonia** runs on Windows, Linux and macOS. It has a toolbar with zoom, view and selection modes, search with progress and cancel, page boxes and hints, measure and overprint preview, and page and outline tabs. Its Edit toggle sets AnnotationEditing, its tool list sets AnnotationTool, form field changes are shown in the status line, and Save... picks a file with StorageProvider.SaveFilePickerAsync and saves the edited document with Core.Document.SaveToFile.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFViewer x:Name="AvaloniaPDFViewer1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ArtBoxColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `BackgroundProperty` | `IBrush` | `TsgcAvaloniaPDFViewer` |
| `BleedBoxColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `CacheSizeProperty` | `int` | `TsgcAvaloniaPDFViewer` |
| `CropBoxColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `DocumentProperty` | `TsgcPDFDocument` | `TsgcAvaloniaPDFViewer` |
| `MeasureModeProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `MeasureUnitProperty` | `TsgcPDFMeasureUnit` | `TsgcAvaloniaPDFViewer` |
| `MediaBoxColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `OpenLinksInBrowserProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `OverprintPreviewProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `PageBoxProperty` | `TsgcPDFPageBox` | `TsgcAvaloniaPDFViewer` |
| `PageCountProperty` | `int` | `TsgcAvaloniaPDFViewer` |
| `PageGapProperty` | `int` | `TsgcAvaloniaPDFViewer` |
| `PageIndexProperty` | `int` | `TsgcAvaloniaPDFViewer` |
| `RenderThreadingProperty` | `TsgcPDFViewRenderThreading` | `TsgcAvaloniaPDFViewer` |
| `SearchColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `SearchCurrentColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `SelectionColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `SelectionModeProperty` | `TsgcPDFViewerSelectionMode` | `TsgcAvaloniaPDFViewer` |
| `ShowPageBoxHintsProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `ShowPageBoxesProperty` | `TsgcPDFPageBoxes` | `TsgcAvaloniaPDFViewer` |
| `ShowPageShadowProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `SourceProperty` | `string` | `TsgcAvaloniaPDFViewer` |
| `TrimBoxColorProperty` | `Color` | `TsgcAvaloniaPDFViewer` |
| `UseUIThemeProperty` | `bool` | `TsgcAvaloniaPDFViewer` |
| `ViewModeProperty` | `TsgcPDFViewerViewMode` | `TsgcAvaloniaPDFViewer` |
| `ViewRotationProperty` | `TsgcPDFViewerRotation` | `TsgcAvaloniaPDFViewer` |
| `ZoomModeProperty` | `TsgcPDFViewerZoomMode` | `TsgcAvaloniaPDFViewer` |
| `ZoomProperty` | `double` | `TsgcAvaloniaPDFViewer` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` | Author of the annotations and replies that the user adds. Default empty. |
| `Color AnnotationColor { get; set; }` | `Color` | Colour of new annotations. Colors.Transparent (the default), or any colour with alpha 0, uses the usual colour of each tool. |
| `bool AnnotationEditing { get; set; }` | `bool` | Lets the user select, move, resize and delete annotations, edit their notes and add new ones. Links are then selected instead of followed. Setting it to false clears the selection and keeps the tool, because the tools also work while AnnotationEditing is false. Default false. |
| `string AnnotationStampName { get; set; }` | `string` | Name of the stamp that vatStamp places. Default "Approved". |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | Tool for the next annotation placed on a page, whether AnnotationEditing is true or false: vatNone (default), vatNote, vatFreeText, vatHighlight, vatUnderline, vatStrikeOut, vatLine, vatArrow, vatSquare, vatCircle, vatInk or vatStamp. After one annotation is added the tool goes back to vatNone. |
| `Color ArtBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults gray #FF808080, black, blue #FF0000FF, green #FF008000 and red. The colour type is Avalonia.Media.Color. |
| `IBrush Background { get; set; }` | `IBrush` | Area around the pages. Default #ABABAB. |
| `Color BleedBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults gray #FF808080, black, blue #FF0000FF, green #FF008000 and red. The colour type is Avalonia.Media.Color. |
| `int CacheSize { get; set; }` | `int` | Maximum number of rendered pages kept in memory. Default 12. |
| `TsgcPDFViewCore Core { get; }` | [TsgcPDFViewCore](../types/TsgcPDFViewCore.md) | The viewer core that lays out, renders and hit tests the pages. |
| `Color CropBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults gray #FF808080, black, blue #FF0000FF, green #FF008000 and red. The colour type is Avalonia.Media.Color. |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` | Shows a TsgcPDFDocument that you own. The viewer renders it on the UI thread; a document loaded by the viewer (Source, LoadFromFile, LoadFromStream, LoadFromBytes) is rendered in the background. |
| `Control Editor { get; }` | `Control` | Read only. The editor shown over a field or a new FreeText annotation: a TextBox, ComboBox or ListBox. Null when no editor is open. |
| `bool FormFilling { get; set; }` | `bool` | Lets the user fill text fields, check boxes, radio buttons, combo boxes and list boxes. Default true. |
| `bool HasSelection { get; }` | `bool` | Text selection and copy. |
| `bool MeasureMode { get; set; }` | `bool` | A left button drag on a page measures a distance. Default false. See Viewer Inspection Tools. |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | Unit of the measure label and the box hints: pmuPoints, pmuMillimeters (default), pmuCentimeters or pmuInches. |
| `Color MediaBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults gray #FF808080, black, blue #FF0000FF, green #FF008000 and red. The colour type is Avalonia.Media.Color. |
| `bool OpenLinksInBrowser { get; set; }` | `bool` | A click on an http, https or mailto link opens it with the default application. Default false. |
| `bool OverprintPreview { get; set; }` | `bool` | Simulates overprint like the Overprint Preview of Acrobat. The pages and the thumbnails are rendered again. Default false. |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | The page boundary shown. ppbCropBox (default) is the visible region; ppbMediaBox, ppbBleedBox, ppbTrimBox or ppbArtBox show that box instead. See Page Boxes. |
| `int PageCount { get; }` | `int` | Read only. Number of pages of the document shown. |
| `int PageGap { get; set; }` | `int` | Space between pages in pixels. Default 10. |
| `int PageIndex { get; set; }` | `int` | Current page, zero based. Binds two way by default. |
| `string Password { get; set; }` | `string` | Password used to open encrypted files. Set it before loading. |
| `TsgcPDFViewRenderThreading RenderThreading { get; set; }` | [TsgcPDFViewRenderThreading](../types/TsgcPDFViewRenderThreading.md) | vrtBackground (default) renders on a worker thread with its own copy of the document; vrtUIThread renders on the UI thread. |
| `Color SearchColor { get; set; }` | `Color` | Colours of the text selection, the search matches and the current match, with alpha. Defaults #6050C0F0, #60FFFF80 and #80FFA040. |
| `Color SearchCurrentColor { get; set; }` | `Color` | Colours of the text selection, the search matches and the current match, with alpha. Defaults #6050C0F0, #60FFFF80 and #80FFA040. |
| `int SearchIndex { get; }` | `int` | Search. Every match is highlighted and the current one is scrolled into view. |
| `int SearchResults { get; }` | `int` | Search. Every match is highlighted and the current one is scrolled into view. |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | Read only. The selected annotation, null when there is none. |
| `string SelectedText { get; }` | `string` | Text selection and copy. |
| `Color SelectionColor { get; set; }` | `Color` | Colours of the text selection, the search matches and the current match, with alpha. Defaults #6050C0F0, #60FFFF80 and #80FFA040. |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | What a left button drag does: psmText (default) selects text, psmHand pans, psmZoom draws a zoom marquee. |
| `bool ShowAnnotationPopups { get; set; }` | `bool` | A click on an annotation with contents or replies opens its note popup. Default true. |
| `bool ShowPageBoxHints { get; set; }` | `bool` | A tooltip over a page lists the boxes that contain the pointer with their size. Default false. |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](../types/TsgcPDFPageBoxes.md) | Outlines the boxes of the set over the pages, only those the page defines. Default None. In XAML: `ShowPageBoxes="ppbBleedBox, ppbTrimBox"`. |
| `bool ShowPageShadow { get; set; }` | `bool` | Draws a shadow under the pages. Default true. |
| `string Source { get; set; }` | `string` | Loads a file. Null or empty closes the document. Can be set in XAML. |
| `Color TrimBoxColor { get; set; }` | `Color` | Colours of the box outlines. Defaults gray #FF808080, black, blue #FF0000FF, green #FF008000 and red. The colour type is Avalonia.Media.Color. |
| `bool UseUITheme { get; set; }` | `bool` | Paints the area around the pages, the annotation pop up and the selection with the sgcUI application theme, with the esegece.sgcUICore.sgcPDF package in the application. The thumbnail and outline views have the same property. Default false. See Theme in TsgcPDFViewerControl. |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) | pvmContinuous (default), pvmSinglePage or pvmTwoPage. |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) | pvr0 (default), pvr90, pvr180 or pvr270: turns the view of every page 90 degrees at a time, clockwise, on top of the page's own /Rotate. The fit zoom modes, scrolling, the thumbnails, text selection, links, annotations and form fields follow it. The document is not changed. PageRotation returns the rotation shown. |
| `double Zoom { get; set; }` | `double` | Zoom in percent, 5 to 1600, default 100. Setting it switches ZoomMode to zmCustom. Binds two way by default. |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) | zmCustom, zmFitWidth (default), zmFitPage, zmActualSize or zmFitHeight. zmFitHeight makes the whole height of the current page fit the view height. The fit modes are computed again when the viewer is resized. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAnnotationAdd` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The user added an annotation with a tool, or a reply in the popup. |
| `OnAnnotationChange` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The user moved, resized or edited an annotation. |
| `OnAnnotationClick` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | An annotation with contents or replies was clicked. Set AHandled to skip the popup. While AnnotationEditing is true, it fires on a double click on any annotation. |
| `OnAnnotationDelete` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | An annotation is about to be deleted with its replies. Set AAllow to false to keep it. |
| `OnAnnotationSelect` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | The selected annotation changed. AAnnotation is null when the selection was cleared. |
| `OnDocumentChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Current page, zoom, layer visibility or document changed. |
| `OnFieldChange` | [TsgcPDFViewerFieldChangeEvent](../types/TsgcPDFViewerFieldChangeEvent.md) | The user changed the value of a form field. It fires once when an editor commits its value, and not when Esc closes the editor. |
| `OnLayerChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Current page, zoom, layer visibility or document changed. |
| `OnLinkClick` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) | A link was clicked. AURI is empty for a link to a page of the document. Set AHandled to skip the default action. |
| `OnLoadProgress` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | Progress of loading a document. |
| `OnMarqueeZoom` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | A zoom marquee was drawn (SelectionMode psmZoom). |
| `OnMeasure` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | A measure drag finished. ADistance is in real points (1/72 inch), /UserUnit applied. |
| `OnPageBoxHint` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | The box hint under the pointer changed. Empty when the pointer left the pages. |
| `OnPageChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Current page, zoom, layer visibility or document changed. |
| `OnPageMouseDown` | [TsgcPDFViewPageMouseDownEvent](../types/TsgcPDFViewPageMouseDownEvent.md) | A mouse button was pressed over a page. AButton is vmbLeft, vmbRight or vmbMiddle, AShift combines vssShift, vssCtrl and vssAlt, and X and Y are in PDF user space. Set AHandled to take over the press: the viewer does not select text, pan, zoom, measure or follow links until the button is released. See Pointer, Touch and Keyboard. |
| `OnPageMouseMove` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | The pointer moved over a page, also while panning or drawing a marquee. X and Y are in PDF user space. |
| `OnPaintPage` | [TsgcAvaloniaPDFViewerPaintPageEvent](../types/TsgcAvaloniaPDFViewerPaintPageEvent.md) | Fired for each visible page after the viewer has drawn the page and its overlays. AContext draws in device pixels of the viewport, the units of PageToDevice and GetPageRect, and ARect is the page rectangle in those pixels. Dispose every state that the handler pushes on AContext, for example with using, because an unbalanced push throws. |
| `OnRenderProgress` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | Progress of a page render. A cancelled page is shown once as rendered so far and rendered again later. |
| `OnSearchProgress` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) | Progress of FindText. Set ACancel to stop. |
| `OnZoomChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Current page, zoom, layer visibility or document changed. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | The topmost annotation at a point in device pixels of the viewport, null when there is none. Replies, popups, form widgets and hidden annotations are skipped, and links are only returned while AnnotationEditing is true. |
| `void AnnotationsChanged()` | `void` | Call it after changing the annotations of the document in code. The viewer repaints and drops the selection or popup of a removed annotation. |
| `int CachedPageCount()` | `int` | Rendering and cache control. |
| `void ClearCache()` | `void` | Rendering and cache control. |
| `void ClearSearch()` | `void` | Search. Every match is highlighted and the current one is scrolled into view. |
| `void ClearSelection()` | `void` | Text selection and copy. |
| `void Close()` | `void` | Open and close a document. LoadFromStream reads the stream into memory. |
| `void CloseAnnotationPopup()` | `void` | Open the note popup of an annotation from code, and close it. Closing the popup keeps an edited note. |
| `void CopyToClipboard()` | `void` | Text selection and copy. |
| `bool DeleteSelectedAnnotation()` | `bool` | Select an annotation, null clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is true, fires OnAnnotationDelete and returns true when the annotation was deleted with its replies. |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` | Map device pixels of the control to a page and PDF user space and back. These are physical pixels, not device independent units, see Pointer, Touch and Keyboard. |
| `void EditWidget(TsgcPDFViewerWidget AWidget)` | `void` | The form field widgets in tab order. GetWidget returns null for an index out of range. EditWidget activates a widget as a click does: it toggles a check box or a radio button, or opens the editor of a text, combo or list field. A TsgcPDFViewerWidget has Field, PageIndex and Rect (PDF user space). |
| `bool FindNext()` | `bool` | Search. Every match is highlighted and the current one is scrolled into view. |
| `bool FindPrevious()` | `bool` | Search. Every match is highlighted and the current one is scrolled into view. |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` | Search. Every match is highlighted and the current one is scrolled into view. |
| `void FirstPage()` | `void` | Navigation. |
| `void GetLayers(TsgcStringList AList)` | `void` | Optional content (layers) of the document. |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](../types/TsgcPDFViewRect.md) | Map device pixels of the control to a page and PDF user space and back. These are physical pixels, not device independent units, see Pointer, Touch and Keyboard. |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](../types/TsgcPDFViewerSearchMatch.md) | Search. Every match is highlighted and the current one is scrolled into view. |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](../types/TsgcPDFViewerWidget.md) | The form field widgets in tab order. GetWidget returns null for an index out of range. EditWidget activates a widget as a click does: it toggles a check box or a radio button, or opens the editor of a text, combo or list field. A TsgcPDFViewerWidget has Field, PageIndex and Rect (PDF user space). |
| `void GotoAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` | Scrolls the annotation into view. While AnnotationEditing is true it is also selected. |
| `void GotoDestination(int APageIndex, double ATop, bool AHasTop)` | `void` | Navigation. |
| `void GotoPage(int APageIndex)` | `void` | Navigation. |
| `void LastPage()` | `void` | Navigation. |
| `bool LayerVisible(int AObjectNumber)` | `bool` | Optional content (layers) of the document. |
| `bool LayerVisible(string AName)` | `bool` | Optional content (layers) of the document. |
| `void LoadFromBytes(byte[] AData)` | `void` | Open and close a document. LoadFromStream reads the stream into memory. |
| `void LoadFromFile(string AFileName)` | `void` | Open and close a document. LoadFromStream reads the stream into memory. |
| `void LoadFromStream(Stream AStream)` | `void` | Open and close a document. LoadFromStream reads the stream into memory. |
| `void NextPage()` | `void` | Navigation. |
| `void PageToDevice(int APageIndex, double APDFX, double APDFY, out int X, out int Y)` | `void` | Map device pixels of the control to a page and PDF user space and back. These are physical pixels, not device independent units, see Pointer, Touch and Keyboard. |
| `void PrevPage()` | `void` | Navigation. |
| `void RefreshLayout()` | `void` | Zoom by steps or to a rectangle in PDF user space. RefreshLayout reads the page geometry again, keeping the current page: call it after changing Rotate, a page box or UserUnit of a page shown. |
| `void Render(DrawingContext context)` | `void` | |
| `TsgcPDFViewPageBitmap RenderPageBitmap(int APageIndex, double AZoomPercent, int ADPI)` | [TsgcPDFViewPageBitmap](../types/TsgcPDFViewPageBitmap.md) | Rendering and cache control. |
| `void RenderVisiblePages()` | `void` | Rendering and cache control. |
| `void RotateLeft()` | `void` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `void RotateRight()` | `void` | Turn the view 90 degrees counterclockwise (RotateLeft) or clockwise (RotateRight): they change ViewRotation. The document is not changed. |
| `void SelectAll()` | `void` | Text selection and copy. |
| `void SelectAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` | Select an annotation, null clears the selection. DeleteSelectedAnnotation works while AnnotationEditing is true, fires OnAnnotationDelete and returns true when the annotation was deleted with its replies. |
| `void SelectPage(int APageIndex)` | `void` | Text selection and copy. |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` | Text selection and copy. |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` | Optional content (layers) of the document. |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` | Optional content (layers) of the document. |
| `void ShowAnnotationPopup(TsgcPDFAnnotation AAnnotation)` | `void` | Open the note popup of an annotation from code, and close it. Closing the popup keeps an edited note. |
| `int WidgetCount()` | `int` | The form field widgets in tab order. GetWidget returns null for an index out of range. EditWidget activates a widget as a click does: it toggles a check box or a radio button, or opens the editor of a text, combo or list field. A TsgcPDFViewerWidget has Field, PageIndex and Rect (PDF user space). |
| `void ZoomIn()` | `void` | Zoom by steps or to a rectangle in PDF user space. RefreshLayout reads the page geometry again, keeping the current page: call it after changing Rotate, a page box or UserUnit of a page shown. |
| `void ZoomOut()` | `void` | Zoom by steps or to a rectangle in PDF user space. RefreshLayout reads the page geometry again, keeping the current page: call it after changing Rotate, a page box or UserUnit of a page shown. |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` | Zoom by steps or to a rectangle in PDF user space. RefreshLayout reads the page geometry again, keeping the current page: call it after changing Rotate, a page box or UserUnit of a page shown. |

