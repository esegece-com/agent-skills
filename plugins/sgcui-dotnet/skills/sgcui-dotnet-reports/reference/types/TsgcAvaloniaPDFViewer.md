# TsgcAvaloniaPDFViewer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` |
| `Color AnnotationColor { get; set; }` | `Color` |
| `bool AnnotationEditing { get; set; }` | `bool` |
| `string AnnotationStampName { get; set; }` | `string` |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](TsgcPDFViewerAnnotationTool.md) |
| `Color ArtBoxColor { get; set; }` | `Color` |
| `IBrush Background { get; set; }` | `IBrush` |
| `Color BleedBoxColor { get; set; }` | `Color` |
| `int CacheSize { get; set; }` | `int` |
| `TsgcPDFViewCore Core { get; }` | [TsgcPDFViewCore](TsgcPDFViewCore.md) |
| `Color CropBoxColor { get; set; }` | `Color` |
| `TsgcPDFDocument Document { get; set; }` | [TsgcPDFDocument](TsgcPDFDocument.md) |
| `Control Editor { get; }` | `Control` |
| `bool FormFilling { get; set; }` | `bool` |
| `bool HasSelection { get; }` | `bool` |
| `bool MeasureMode { get; set; }` | `bool` |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](TsgcPDFMeasureUnit.md) |
| `Color MediaBoxColor { get; set; }` | `Color` |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](TsgcPDFPageBox.md) |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `string Password { get; set; }` | `string` |
| `TsgcPDFViewRenderThreading RenderThreading { get; set; }` | [TsgcPDFViewRenderThreading](TsgcPDFViewRenderThreading.md) |
| `Color SearchColor { get; set; }` | `Color` |
| `Color SearchCurrentColor { get; set; }` | `Color` |
| `int SearchIndex { get; }` | `int` |
| `int SearchResults { get; }` | `int` |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `string SelectedText { get; }` | `string` |
| `Color SelectionColor { get; set; }` | `Color` |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](TsgcPDFViewerSelectionMode.md) |
| `bool ShowAnnotationPopups { get; set; }` | `bool` |
| `bool ShowPageBoxHints { get; set; }` | `bool` |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](TsgcPDFPageBoxes.md) |
| `bool ShowPageShadow { get; set; }` | `bool` |
| `string Source { get; set; }` | `string` |
| `Color TrimBoxColor { get; set; }` | `Color` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](TsgcPDFViewerZoomMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAnnotationAdd` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationChange` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationClick` | [TsgcPDFViewerAnnotationClickEvent](TsgcPDFViewerAnnotationClickEvent.md) |
| `OnAnnotationDelete` | [TsgcPDFViewerAnnotationDeleteEvent](TsgcPDFViewerAnnotationDeleteEvent.md) |
| `OnAnnotationSelect` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `OnDocumentChange` | [TNotifyEvent](TNotifyEvent.md) |
| `OnFieldChange` | [TsgcPDFViewerFieldChangeEvent](TsgcPDFViewerFieldChangeEvent.md) |
| `OnLayerChange` | [TNotifyEvent](TNotifyEvent.md) |
| `OnLinkClick` | [TsgcPDFViewerLinkClickEvent](TsgcPDFViewerLinkClickEvent.md) |
| `OnLoadProgress` | [TsgcPDFLoadProgressEvent](TsgcPDFLoadProgressEvent.md) |
| `OnMarqueeZoom` | [TsgcPDFViewerMarqueeZoomEvent](TsgcPDFViewerMarqueeZoomEvent.md) |
| `OnMeasure` | [TsgcPDFViewerMeasureEvent](TsgcPDFViewerMeasureEvent.md) |
| `OnPageBoxHint` | [TsgcPDFViewerPageBoxHintEvent](TsgcPDFViewerPageBoxHintEvent.md) |
| `OnPageChange` | [TNotifyEvent](TNotifyEvent.md) |
| `OnPageMouseDown` | [TsgcPDFViewPageMouseDownEvent](TsgcPDFViewPageMouseDownEvent.md) |
| `OnPageMouseMove` | [TsgcPDFViewerPageMouseMoveEvent](TsgcPDFViewerPageMouseMoveEvent.md) |
| `OnPaintPage` | [TsgcAvaloniaPDFViewerPaintPageEvent](TsgcAvaloniaPDFViewerPaintPageEvent.md) |
| `OnRenderProgress` | [TsgcPDFViewerRenderProgressEvent](TsgcPDFViewerRenderProgressEvent.md) |
| `OnSearchProgress` | [TsgcPDFViewerSearchProgressEvent](TsgcPDFViewerSearchProgressEvent.md) |
| `OnZoomChange` | [TNotifyEvent](TNotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `void AnnotationsChanged()` | `void` |
| `int CachedPageCount()` | `int` |
| `void ClearCache()` | `void` |
| `void ClearSearch()` | `void` |
| `void ClearSelection()` | `void` |
| `void Close()` | `void` |
| `void CloseAnnotationPopup()` | `void` |
| `void CopyToClipboard()` | `void` |
| `bool DeleteSelectedAnnotation()` | `bool` |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` |
| `void EditWidget(TsgcPDFViewerWidget AWidget)` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` |
| `void FirstPage()` | `void` |
| `void GetLayers(TsgcStringList AList)` | `void` |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](TsgcPDFViewRect.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](TsgcPDFViewerSearchMatch.md) |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](TsgcPDFViewerWidget.md) |
| `void GotoAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void GotoDestination(int APageIndex, double ATop, bool AHasTop)` | `void` |
| `void GotoPage(int APageIndex)` | `void` |
| `void LastPage()` | `void` |
| `bool LayerVisible(int AObjectNumber)` | `bool` |
| `bool LayerVisible(string AName)` | `bool` |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void NextPage()` | `void` |
| `void PageToDevice(int APageIndex, double APDFX, double APDFY, out int X, out int Y)` | `void` |
| `void PrevPage()` | `void` |
| `void RefreshLayout()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `TsgcPDFViewPageBitmap RenderPageBitmap(int APageIndex, double AZoomPercent, int ADPI)` | [TsgcPDFViewPageBitmap](TsgcPDFViewPageBitmap.md) |
| `void RenderVisiblePages()` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void SelectAll()` | `void` |
| `void SelectAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void SelectPage(int APageIndex)` | `void` |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` |
| `void ShowAnnotationPopup(TsgcPDFAnnotation AAnnotation)` | `void` |
| `int WidgetCount()` | `int` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` |

