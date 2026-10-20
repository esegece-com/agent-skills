# TsgcPDFViewCore

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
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
| `string FileName { get; }` | `string` |
| `bool HasSelection { get; }` | `bool` |
| `TsgcPDFViewLayout Layout { get; }` | [TsgcPDFViewLayout](TsgcPDFViewLayout.md) |
| `bool MeasureMode { get; set; }` | `bool` |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](TsgcPDFMeasureUnit.md) |
| `uint MediaBoxColor { get; set; }` | `uint` |
| `TsgcPDFViewTextEvent OnCopyText { get; set; }` | [TsgcPDFViewTextEvent](TsgcPDFViewTextEvent.md) |
| `TNotifyEvent OnDocumentChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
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
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](TsgcPDFViewerRenderProgressEvent.md) |
| `TsgcPDFViewerSearchProgressEvent OnSearchProgress { get; set; }` | [TsgcPDFViewerSearchProgressEvent](TsgcPDFViewerSearchProgressEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](TsgcPDFPageBox.md) |
| `string PageBoxHint { get; }` | `string` |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `string Password { get; set; }` | `string` |
| `TsgcPDFViewRenderThreading RenderThreading { get; set; }` | [TsgcPDFViewRenderThreading](TsgcPDFViewRenderThreading.md) |
| `double Scale { get; }` | `double` |
| `int ScrollX { get; set; }` | `int` |
| `int ScrollY { get; set; }` | `int` |
| `uint SearchColor { get; set; }` | `uint` |
| `uint SearchCurrentColor { get; set; }` | `uint` |
| `int SearchIndex { get; }` | `int` |
| `int SearchResults { get; }` | `int` |
| `string SelectedText { get; }` | `string` |
| `uint SelectionColor { get; set; }` | `uint` |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](TsgcPDFViewerSelectionMode.md) |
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
| `int CachedPageCount()` | `int` |
| `void ClearCache()` | `void` |
| `void ClearSearch()` | `void` |
| `void ClearSelection()` | `void` |
| `void Close()` | `void` |
| `void CopyToClipboard()` | `void` |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` |
| `void Dispose()` | `void` |
| `void ExecuteLink(int APageIndex, TsgcPDFViewerLink ALink)` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` |
| `void FirstPage()` | `void` |
| `void GetLayers(TsgcStringList AList)` | `void` |
| `void GetOverlays(List<TsgcPDFViewOverlayItem> AList)` | `void` |
| `TsgcPDFViewerLink[] GetPageLinks(int APageIndex)` | [TsgcPDFViewerLink[]](TsgcPDFViewerLink.md) |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](TsgcPDFViewRect.md) |
| `TsgcPDFViewPaintItem[] GetPaintItems()` | [TsgcPDFViewPaintItem[]](TsgcPDFViewPaintItem.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](TsgcPDFViewerSearchMatch.md) |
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
| `void SelectPage(int APageIndex)` | `void` |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` |
| `void SetViewport(int AWidth, int AHeight, double APixelsPerInch)` | `void` |
| `void ZoomAtPoint(double AZoom, int X, int Y)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` |

