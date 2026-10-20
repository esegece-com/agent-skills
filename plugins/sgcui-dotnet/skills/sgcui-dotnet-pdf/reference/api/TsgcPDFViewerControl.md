# TsgcPDFViewerControl

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFViewerControl (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AnnotationAuthor { get; set; }` | `string` |
| `Color AnnotationColor { get; set; }` | `Color` |
| `bool AnnotationEditing { get; set; }` | `bool` |
| `string AnnotationStampName { get; set; }` | `string` |
| `TsgcPDFViewerAnnotationTool AnnotationTool { get; set; }` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) |
| `Color ArtBoxColor { get; set; }` | `Color` |
| `Color BackgroundColor { get; set; }` | `Color` |
| `Color BleedBoxColor { get; set; }` | `Color` |
| `int CacheSize { get; set; }` | `int` |
| `Color CropBoxColor { get; set; }` | `Color` |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` |
| `int DocumentHeight { get; }` | `int` |
| `int DocumentWidth { get; }` | `int` |
| `Control Editor { get; }` | `Control` |
| `string FileName { get; set; }` | `string` |
| `bool FormFilling { get; set; }` | `bool` |
| `bool HasSelection { get; }` | `bool` |
| `TsgcPDFMeasurePoint MeasureEnd { get; }` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) |
| `bool MeasureMode { get; set; }` | `bool` |
| `int MeasurePageIndex { get; }` | `int` |
| `TsgcPDFMeasurePoint MeasureStart { get; }` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) |
| `Color MediaBoxColor { get; set; }` | `Color` |
| `TsgcPDFViewerAnnotationEvent OnAnnotationAdd { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationChange { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerAnnotationClickEvent OnAnnotationClick { get; set; }` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) |
| `TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete { get; set; }` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) |
| `TsgcPDFViewerAnnotationEvent OnAnnotationSelect { get; set; }` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) |
| `TsgcPDFViewerFieldChangeEvent OnFieldChange { get; set; }` | [TsgcPDFViewerFieldChangeEvent](../types/TsgcPDFViewerFieldChangeEvent.md) |
| `TNotifyEvent OnLayerChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TsgcPDFViewerLinkClickEvent OnLinkClick { get; set; }` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) |
| `TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom { get; set; }` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) |
| `TsgcPDFViewerMeasureEvent OnMeasure { get; set; }` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) |
| `TsgcPDFViewerPageBoxHintEvent OnPageBoxHint { get; set; }` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) |
| `TNotifyEvent OnPageChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TsgcPDFViewerPageMouseDownEvent OnPageMouseDown { get; set; }` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) |
| `TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove { get; set; }` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) |
| `TsgcPDFViewerPaintPageEvent OnPaintPage { get; set; }` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) |
| `TsgcPDFViewerRenderProgressEvent OnRenderProgress { get; set; }` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) |
| `TsgcPDFViewerSearchProgressEvent OnSearchProgress { get; set; }` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) |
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
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) |
| `string SelectedText { get; }` | `string` |
| `Color SelectionColor { get; set; }` | `Color` |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) |
| `bool ShowAnnotationPopups { get; set; }` | `bool` |
| `bool ShowPageBoxHints { get; set; }` | `bool` |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](../types/TsgcPDFPageBoxes.md) |
| `bool ShowPageShadow { get; set; }` | `bool` |
| `Color TrimBoxColor { get; set; }` | `Color` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFAnnotation AnnotationAt(int X, int Y)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) |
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
| `TRect GetPageRect(int APageIndex)` | [TRect](../types/TRect.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](../types/TsgcPDFViewerSearchMatch.md) |
| `TsgcPDFViewerWidget GetWidget(int AIndex)` | [TsgcPDFViewerWidget](../types/TsgcPDFViewerWidget.md) |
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
| `TsgcPDFTextExtractor PageText(int APageIndex)` | `TsgcPDFTextExtractor` |
| `TPoint PageToDevice(int APageIndex, double APDFX, double APDFY)` | [TPoint](../types/TPoint.md) |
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

