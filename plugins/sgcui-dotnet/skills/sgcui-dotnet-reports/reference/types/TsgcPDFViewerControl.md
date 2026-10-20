# TsgcPDFViewerControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms

## Properties

| Property | Type |
| --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` |
| `Color AnnotationColor { get; set; }` | `Color` |
| `bool AnnotationEditing { get; set; }` | `bool` |
| `string AnnotationStampName { get; set; }` | `string` |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](TsgcPDFViewerAnnotationTool.md) |
| `Color ArtBoxColor { get; set; }` | `Color` |
| `Color BackgroundColor { get; set; }` | `Color` |
| `Color BleedBoxColor { get; set; }` | `Color` |
| `int CacheSize { get; set; }` | `int` |
| `Color CropBoxColor { get; set; }` | `Color` |
| `TsgcPDFDocument Document { get; set; }` | [TsgcPDFDocument](TsgcPDFDocument.md) |
| `int DocumentHeight { get; }` | `int` |
| `int DocumentWidth { get; }` | `int` |
| `Control Editor { get; }` | `Control` |
| `string FileName { get; set; }` | `string` |
| `bool FormFilling { get; set; }` | `bool` |
| `bool HasSelection { get; }` | `bool` |
| `TsgcPDFMeasurePoint MeasureEnd { get; }` | [TsgcPDFMeasurePoint](TsgcPDFMeasurePoint.md) |
| `bool MeasureMode { get; set; }` | `bool` |
| `int MeasurePageIndex { get; }` | `int` |
| `TsgcPDFMeasurePoint MeasureStart { get; }` | [TsgcPDFMeasurePoint](TsgcPDFMeasurePoint.md) |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](TsgcPDFMeasureUnit.md) |
| `Color MediaBoxColor { get; set; }` | `Color` |
| `TsgcPDFViewerAnnotationEvent OnAnnotationAdd { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationChange { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationClickEvent OnAnnotationClick { get; set; }` | [TsgcPDFViewerAnnotationClickEvent](TsgcPDFViewerAnnotationClickEvent.md) |
| `TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete { get; set; }` | [TsgcPDFViewerAnnotationDeleteEvent](TsgcPDFViewerAnnotationDeleteEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationSelect { get; set; }` | [TsgcPDFViewerAnnotationEvent](TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerFieldChangeEvent OnFieldChange { get; set; }` | [TsgcPDFViewerFieldChangeEvent](TsgcPDFViewerFieldChangeEvent.md) |
| `TNotifyEvent OnLayerChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFViewerLinkClickEvent OnLinkClick { get; set; }` | [TsgcPDFViewerLinkClickEvent](TsgcPDFViewerLinkClickEvent.md) |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](TsgcPDFLoadProgressEvent.md) |
| `TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom { get; set; }` | [TsgcPDFViewerMarqueeZoomEvent](TsgcPDFViewerMarqueeZoomEvent.md) |
| `TsgcPDFViewerMeasureEvent OnMeasure { get; set; }` | [TsgcPDFViewerMeasureEvent](TsgcPDFViewerMeasureEvent.md) |
| `TsgcPDFViewerPageBoxHintEvent OnPageBoxHint { get; set; }` | [TsgcPDFViewerPageBoxHintEvent](TsgcPDFViewerPageBoxHintEvent.md) |
| `TNotifyEvent OnPageChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFViewerPageMouseDownEvent OnPageMouseDown { get; set; }` | [TsgcPDFViewerPageMouseDownEvent](TsgcPDFViewerPageMouseDownEvent.md) |
| `TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove { get; set; }` | [TsgcPDFViewerPageMouseMoveEvent](TsgcPDFViewerPageMouseMoveEvent.md) |
| `TsgcPDFViewerPaintPageEvent OnPaintPage { get; set; }` | [TsgcPDFViewerPaintPageEvent](TsgcPDFViewerPaintPageEvent.md) |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](TsgcPDFViewerRenderProgressEvent.md) |
| `TsgcPDFViewerSearchProgressEvent OnSearchProgress { get; set; }` | [TsgcPDFViewerSearchProgressEvent](TsgcPDFViewerSearchProgressEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](TsgcPDFPageBox.md) |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `Type RendererClass { get; set; }` | `Type` |
| `double Scale { get; }` | `double` |
| `int ScrollX { get; }` | `int` |
| `int ScrollY { get; }` | `int` |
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
| `Color TrimBoxColor { get; set; }` | `Color` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](TsgcPDFViewerZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](TsgcPDFAnnotation.md) |
| `void AnnotationsChanged()` | `void` |
| `int CachedPageCount()` | `int` |
| `void ClearCache()` | `void` |
| `void ClearMeasure()` | `void` |
| `void ClearSearch()` | `void` |
| `void ClearSelection()` | `void` |
| `void Close()` | `void` |
| `void CloseAnnotationPopup()` | `void` |
| `void CopyToClipboard()` | `void` |
| `PrintDocument CreatePrintDocument()` | `PrintDocument` |
| `bool DeleteSelectedAnnotation()` | `bool` |
| `bool DeviceToPage(int X, int Y, out int APageIndex, out double APDFX, out double APDFY)` | `bool` |
| `void EditWidget(TsgcPDFViewerWidget AWidget)` | `void` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` |
| `void FirstPage()` | `void` |
| `void GetLayers(TsgcStringList AList)` | `void` |
| `TRect GetPageRect(int APageIndex)` | [TRect](TRect.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](TsgcPDFViewerSearchMatch.md) |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](TsgcPDFViewerWidget.md) |
| `void GotoAnnotation(TsgcPDFAnnotation AAnnotation)` | `void` |
| `void GotoPage(int APageIndex)` | `void` |
| `void LastPage()` | `void` |
| `bool LayerVisible(int AObjectNumber)` | `bool` |
| `bool LayerVisible(string AName)` | `bool` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `string MeasureUnitName()` | `string` |
| `void NextPage()` | `void` |
| `string PageBoxHint(int APageIndex, double X, double Y)` | `string` |
| `int PageRotation(int APageIndex)` | `int` |
| `TsgcPDFTextExtractor PageText(int APageIndex)` | [TsgcPDFTextExtractor](TsgcPDFTextExtractor.md) |
| `TPoint PageToDevice(int APageIndex, double APDFX, double APDFY)` | [TPoint](TPoint.md) |
| `double PointsToUnit(double AValue, double AUserUnit)` | `double` |
| `void PrevPage()` | `void` |
| `void Print(int AFromPage, int AToPage, string ATitle)` | `void` |
| `bool PrintDialog(string ATitle)` | `bool` |
| `void RefreshLayout()` | `void` |
| `void RenderPageToBitmap(int APageIndex, ref Bitmap ABitmap, double AZoomPercent, int ADPI)` | `void` |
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

