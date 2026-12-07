# TsgcPDFViewCore

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Overview

**TsgcPDFViewCore** (namespace esegece.sgcPDF, package **esegece.sgcPDF**) is the platform neutral engine of TsgcWpfPDFViewer and TsgcAvaloniaPDFViewer. It has no reference to a UI framework and builds for every target of the library, .NET Standard 2.0 included. Use it to write a PDF viewer for another UI framework: the core lays out the pages, renders them to BGRA bitmaps, hit tests links and text, and keeps the selection, the search and the measure state. The host draws the bitmaps and the overlays, and forwards the pointer and keyboard input. For annotation editing and form filling the core also asks the host to show an editor or a note popup, with OnShowEditor and OnShowPopup, so a host can use the native controls of its framework.

| Member | Description |
| --- | --- |
| TsgcPDFViewCore(SynchronizationContext AContext) | AContext is the UI context render results and events are posted to. With null the pages are rendered on the calling thread and the host calls RenderNext. |
| LoadFromFile, LoadFromStream, LoadFromBytes, Document, Close, Dispose | The document. Dispose stops the render thread. |
| SetViewport(int AWidth, int AHeight, double APixelsPerInch) | Size of the drawing area in device pixels, and its resolution. |
| GetPaintItems(): TsgcPDFViewPaintItem[] | The visible pages: PageIndex, Dest (viewport rectangle) and Bitmap (BGRA premultiplied, top-down, stride Width * 4; null while not rendered). |
| GetOverlays(List<TsgcPDFViewOverlayItem>) | Selection, search matches, page boxes, marquee and measure line: Kind, PageIndex, Points in viewport pixels, Color (ARGB) and Text. |
| MouseDown, MouseMove, MouseUp, MouseLeave, MouseCancel, MouseWheel, KeyDown; Cursor, Capturing | Input in viewport pixels. Cursor tells the host which cursor to show, Capturing when to capture the pointer. MouseCancel drops a press without a release, for example when a touch gesture starts. |
| OnInvalidate, OnLayoutChange | The host repaints, or updates its scroll bars from DocumentWidth, DocumentHeight, ScrollX and ScrollY. |
| Zoom, ZoomMode, ViewMode, PageIndex, SelectionMode, PageBox, ShowPageBoxes, MeasureMode, OverprintPreview... | The same properties, methods and events as the WPF and Avalonia viewers, which forward to the core. |
| AnnotationEditing, AnnotationTool, AnnotationAuthor, AnnotationColor, AnnotationStampName, ShowAnnotationPopups, FormFilling, SelectedAnnotation | Annotation editing and form filling, with the meaning they have in the viewers. AnnotationColor is an ARGB uint here, and 0 (the default) uses the usual colour of each tool. |
| AnnotationAt, SelectAnnotation, DeleteSelectedAnnotation, GotoAnnotation, ShowAnnotationPopup, CloseAnnotationPopup, AnnotationsChanged, WidgetCount, GetWidget, EditWidget | The annotation and form methods that the viewers forward to the core. |
| WidgetAt(int X, int Y), SetFieldValue(TsgcPDFViewerWidget AWidget, string AValue), FocusedWidget | The form field widget at a viewport point (null when there is none), a field value set as the user does (OnFieldChange fires, read only fields are not changed), and the widget that has the focus in tab order. |
| OnAnnotationClick, OnAnnotationSelect, OnAnnotationAdd, OnAnnotationChange, OnAnnotationDelete, OnFieldChange | The annotation and form events. In the core they are delegate properties: assign them with =. |
| OnShowEditor, OnHideEditor (TsgcPDFViewEditorEvent); EditorRequest, GetEditorBounds, CommitEditor(bool ASave), EditorKeyDown | The host shows and removes the editor of a field or of a new FreeText annotation. TsgcPDFViewEditorRequest has Kind (vekText, vekMemo, vekComboBox, vekListBox or vekFreeText), Widget or FreeText, Left, Top, Width, Height and FontSize in viewport pixels, Text, Options, SelectedIndex, MaxLength, BackColor and ForeColor. The host sets its Value function, which returns the text or the selected item of the editor. GetEditorBounds returns the bounds after a scroll or a zoom. The host calls CommitEditor(true) when its editor loses the focus, and passes the keys of its editor to EditorKeyDown, which handles Tab, Esc and Enter. |
| OnShowPopup, OnPopupChange, OnClosePopup (TsgcPDFViewPopupEvent); PopupRequest, AddPopupReply(string AText), GetAnnotationViewRect | The host shows, updates and removes the note popup of an annotation. TsgcPDFViewPopupRequest has Annotation, Header, HeaderBold, Text, Replies, Editable, FocusText and AnchorLeft, AnchorTop, AnchorRight and AnchorBottom, the annotation in viewport pixels. The host sets its Value function, which returns the edited contents. AddPopupReply adds a reply by AnnotationAuthor and returns false when there is no popup or the text is empty. |
| TsgcPDFViewThumbnails(TsgcPDFViewCore) | Layout and rendering of a thumbnail column for a core: SetViewport, GetItemRect, ItemAtPos, GetPaintItems, OnInvalidate. |

### Example: A Custom Host

```csharp
public abstract class TMyPDFHost
{
  TsgcPDFViewCore FCore;

  protected TMyPDFHost()
  {
    // results of the background renderer are posted to the UI thread
    FCore = new TsgcPDFViewCore(SynchronizationContext.Current);
    FCore.OnInvalidate = (Sender) => Invalidate();
    FCore.SetViewport(800, 600, 96);
    FCore.LoadFromFile("sample.pdf");
  }

  // provided by the host framework
  protected abstract void Invalidate();
  protected abstract void DrawPlaceholder(TsgcPDFViewRect ADest);
  protected abstract void DrawBGRA(byte[] ABits, int AWidth, int AHeight, TsgcPDFViewRect ADest);
  protected abstract void DrawOverlay(TsgcPDFViewOverlayItem AItem);

  public void Paint()
  {
    // page bitmaps: BGRA premultiplied, top-down, stride Width * 4
    foreach (TsgcPDFViewPaintItem vItem in FCore.GetPaintItems())
      if (vItem.Bitmap != null && vItem.Bitmap.Bits != null)
        DrawBGRA(vItem.Bitmap.Bits, vItem.Bitmap.Width, vItem.Bitmap.Height, vItem.Dest);
      else
        DrawPlaceholder(vItem.Dest);
    // selection, search matches, page boxes, marquee and measure line
    List<TsgcPDFViewOverlayItem> vOverlays = new List<TsgcPDFViewOverlayItem>();
    FCore.GetOverlays(vOverlays);
    foreach (TsgcPDFViewOverlayItem vOverlay in vOverlays)
      DrawOverlay(vOverlay);
  }

  // input in viewport pixels
  public void Resize(int AWidth, int AHeight)
  {
    FCore.SetViewport(AWidth, AHeight, 96);
  }

  public void LeftDown(int X, int Y, int AClickCount)
  {
    FCore.MouseDown(TsgcPDFViewMouseButton.vmbLeft, X, Y, TsgcPDFViewShiftState.None, AClickCount);
  }

  public void Move(int X, int Y)
  {
    FCore.MouseMove(X, Y, TsgcPDFViewShiftState.None);
  }

  public void LeftUp(int X, int Y)
  {
    FCore.MouseUp(TsgcPDFViewMouseButton.vmbLeft, X, Y, TsgcPDFViewShiftState.None);
  }
}
```

## Properties

| Property | Type |
| --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` |
| `uint AnnotationColor { get; set; }` | `uint` |
| `bool AnnotationEditing { get; set; }` | `bool` |
| `string AnnotationStampName { get; set; }` | `string` |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](TsgcPDFViewerAnnotationTool.md) |
| `uint ArtBoxColor { get; set; }` | `uint` |
| `bool BackgroundRendering { get; }` | `bool` |
| `uint BleedBoxColor { get; set; }` | `uint` |
| `int CacheSize { get; set; }` | `int` |
| `bool Capturing { get; }` | `bool` |
| `uint CropBoxColor { get; set; }` | `uint` |
| `TsgcPDFViewCursor Cursor { get; }` | [TsgcPDFViewCursor](TsgcPDFViewCursor.md) |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` |
| `int DocumentHeight { get; }` | `int` |
| `int DocumentWidth { get; }` | `int` |
| `TsgcPDFViewEditorRequest EditorRequest { get; }` | [TsgcPDFViewEditorRequest](TsgcPDFViewEditorRequest.md) |
| `string FileName { get; }` | `string` |
| `TsgcPDFViewerWidget FocusedWidget { get; }` | [TsgcPDFViewerWidget](TsgcPDFViewerWidget.md) |
| `bool FormFilling { get; set; }` | `bool` |
| `bool HasSelection { get; }` | `bool` |
| `TsgcPDFViewLayout Layout { get; }` | [TsgcPDFViewLayout](TsgcPDFViewLayout.md) |
| `bool MeasureMode { get; set; }` | `bool` |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](TsgcPDFMeasureUnit.md) |
| `uint MediaBoxColor { get; set; }` | `uint` |
| `TsgcPDFViewerAnnotationEvent OnAnnotationAdd { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationChange { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationClickEvent OnAnnotationClick { get; set; }` | [TsgcPDFViewerAnnotationClickEvent](TsgcPDFViewerAnnotationClickEvent.md) |
| `TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete { get; set; }` | [TsgcPDFViewerAnnotationDeleteEvent](TsgcPDFViewerAnnotationDeleteEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationSelect { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewPopupEvent OnClosePopup { get; set; }` | [TsgcPDFViewPopupEvent](TsgcPDFViewPopupEvent.md) |
| `TsgcPDFViewTextEvent OnCopyText { get; set; }` | [TsgcPDFViewTextEvent](TsgcPDFViewTextEvent.md) |
| `TNotifyEvent OnDocumentChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFViewerFieldChangeEvent OnFieldChange { get; set; }` | [TsgcPDFViewerFieldChangeEvent](TsgcPDFViewerFieldChangeEvent.md) |
| `TsgcPDFViewEditorEvent OnHideEditor { get; set; }` | [TsgcPDFViewEditorEvent](TsgcPDFViewEditorEvent.md) |
| `TNotifyEvent OnInvalidate { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnLayerChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnLayoutChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFViewerLinkClickEvent OnLinkClick { get; set; }` | [TsgcPDFViewerLinkClickEvent](TsgcPDFViewerLinkClickEvent.md) |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](TsgcPDFLoadProgressEvent.md) |
| `TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom { get; set; }` | [TsgcPDFViewerMarqueeZoomEvent](TsgcPDFViewerMarqueeZoomEvent.md) |
| `TsgcPDFViewerMeasureEvent OnMeasure { get; set; }` | [TsgcPDFViewerMeasureEvent](TsgcPDFViewerMeasureEvent.md) |
| `TsgcPDFViewTextEvent OnOpenURI { get; set; }` | [TsgcPDFViewTextEvent](TsgcPDFViewTextEvent.md) |
| `TsgcPDFViewerPageBoxHintEvent OnPageBoxHint { get; set; }` | [TsgcPDFViewerPageBoxHintEvent](TsgcPDFViewerPageBoxHintEvent.md) |
| `TNotifyEvent OnPageChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove { get; set; }` | [TsgcPDFViewerPageMouseMoveEvent](TsgcPDFViewerPageMouseMoveEvent.md) |
| `TsgcPDFViewPopupEvent OnPopupChange { get; set; }` | [TsgcPDFViewPopupEvent](TsgcPDFViewPopupEvent.md) |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](TsgcPDFViewerRenderProgressEvent.md) |
| `TsgcPDFViewerSearchProgressEvent OnSearchProgress { get; set; }` | [TsgcPDFViewerSearchProgressEvent](TsgcPDFViewerSearchProgressEvent.md) |
| `TsgcPDFViewEditorEvent OnShowEditor { get; set; }` | [TsgcPDFViewEditorEvent](TsgcPDFViewEditorEvent.md) |
| `TsgcPDFViewPopupEvent OnShowPopup { get; set; }` | [TsgcPDFViewPopupEvent](TsgcPDFViewPopupEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](TsgcPDFPageBox.md) |
| `string PageBoxHint { get; }` | `string` |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `string Password { get; set; }` | `string` |
| `TsgcPDFViewPopupRequest PopupRequest { get; }` | [TsgcPDFViewPopupRequest](TsgcPDFViewPopupRequest.md) |
| `TsgcPDFViewRenderThreading RenderThreading { get; set; }` | [TsgcPDFViewRenderThreading](TsgcPDFViewRenderThreading.md) |
| `double Scale { get; }` | `double` |
| `int ScrollX { get; set; }` | `int` |
| `int ScrollY { get; set; }` | `int` |
| `uint SearchColor { get; set; }` | `uint` |
| `uint SearchCurrentColor { get; set; }` | `uint` |
| `int SearchIndex { get; }` | `int` |
| `int SearchResults { get; }` | `int` |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `string SelectedText { get; }` | `string` |
| `uint SelectionColor { get; set; }` | `uint` |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](TsgcPDFViewerSelectionMode.md) |
| `bool ShowAnnotationPopups { get; set; }` | `bool` |
| `bool ShowPageBoxHints { get; set; }` | `bool` |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](TsgcPDFPageBoxes.md) |
| `bool ShowPageShadow { get; set; }` | `bool` |
| `uint TrimBoxColor { get; set; }` | `uint` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](TsgcPDFViewerZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddPopupReply(string AText)` | `bool` |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `void AnnotationsChanged()` | `void` |
| `int CachedPageCount()` | `int` |
| `void ClearCache()` | `void` |
| `void ClearSearch()` | `void` |
| `void ClearSelection()` | `void` |
| `void Close()` | `void` |
| `void CloseAnnotationPopup()` | `void` |
| `void CommitEditor(bool ASave)` | `void` |
| `void CopyToClipboard()` | `void` |
| `bool DeleteSelectedAnnotation()` | `bool` |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` |
| `void Dispose()` | `void` |
| `void EditWidget(TsgcPDFViewerWidget AWidget)` | `void` |
| `bool EditorKeyDown(TsgcPDFViewKey AKey, TsgcPDFViewShiftState AShift)` | `bool` |
| `void ExecuteLink(int APageIndex, TsgcPDFViewerLink ALink)` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` |
| `void FirstPage()` | `void` |
| `void GetAnnotationViewRect(TsgcPDFAnnotation AAnnotation, out int ALeft, out int ATop, out int ARight, out int ABottom)` | `void` |
| `bool GetEditorBounds(out int ALeft, out int ATop, out int AWidth, out int AHeight)` | `bool` |
| `void GetLayers(TsgcStringList AList)` | `void` |
| `void GetOverlays(List<TsgcPDFViewOverlayItem> AList)` | `void` |
| `TsgcPDFViewerLink[] GetPageLinks(int APageIndex)` | [TsgcPDFViewerLink[]](TsgcPDFViewerLink.md) |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](TsgcPDFViewRect.md) |
| `TsgcPDFViewPaintItem[] GetPaintItems()` | [TsgcPDFViewPaintItem[]](TsgcPDFViewPaintItem.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](TsgcPDFViewerSearchMatch.md) |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](TsgcPDFViewerWidget.md) |
| `void GotoAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void GotoDestination(int APageIndex, double ATop, bool AHasTop)` | `void` |
| `void GotoPage(int APageIndex)` | `void` |
| `bool KeyDown(TsgcPDFViewKey AKey, TsgcPDFViewShiftState AShift)` | `bool` |
| `void LastPage()` | `void` |
| `bool LayerVisible(int AObjectNumber)` | `bool` |
| `bool LayerVisible(string AName)` | `bool` |
| `TsgcPDFViewerLink LinkAt(int X, int Y, out int APageIndex)` | [TsgcPDFViewerLink](TsgcPDFViewerLink.md) |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void MouseCancel()` | `void` |
| `bool MouseDown(TsgcPDFViewMouseButton AButton, int X, int Y, TsgcPDFViewShiftState AShift, int AClickCount)` | `bool` |
| `void MouseLeave()` | `void` |
| `void MouseMove(int X, int Y, TsgcPDFViewShiftState AShift)` | `void` |
| `void MouseUp(TsgcPDFViewMouseButton AButton, int X, int Y, TsgcPDFViewShiftState AShift)` | `void` |
| `bool MouseWheel(int ADelta, int X, int Y, TsgcPDFViewShiftState AShift)` | `bool` |
| `void NextPage()` | `void` |
| `int PageRotation(int APageIndex)` | `int` |
| `TsgcPDFTextExtractor PageText(int APageIndex)` | `TsgcPDFTextExtractor` |
| `void PageToDevice(int APageIndex, double APDFX, double APDFY, out int X, out int Y)` | `void` |
| `void PrevPage()` | `void` |
| `void RefreshLayout()` | `void` |
| `void RenderNext()` | `void` |
| `TsgcPDFViewPageBitmap RenderPageBitmap(int APageIndex, double AZoomPercent, int ADPI)` | [TsgcPDFViewPageBitmap](TsgcPDFViewPageBitmap.md) |
| `void RenderVisiblePages()` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void SelectAll()` | `void` |
| `void SelectAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void SelectPage(int APageIndex)` | `void` |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` |
| `void SetFieldValue(TsgcPDFViewerWidget AWidget, string AValue)` | `void` |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` |
| `void SetViewport(int AWidth, int AHeight, double APixelsPerInch)` | `void` |
| `void ShowAnnotationPopup(TsgcPDFAnnotation AAnnotation)` | `void` |
| `TsgcPDFViewerWidget WidgetAt(int X, int Y)` | [TsgcPDFViewerWidget](TsgcPDFViewerWidget.md) |
| `int WidgetCount()` | `int` |
| `void ZoomAtPoint(double AZoom, int X, int Y)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` |

