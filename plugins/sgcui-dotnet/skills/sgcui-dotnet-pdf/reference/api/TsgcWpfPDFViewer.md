# TsgcWpfPDFViewer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Wpf
host: Wpf
delphi: TsgcPDFViewerFMX (unit sgcPDF_ViewerFMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPDFViewer x:Name="WpfPDFViewer1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ArtBoxColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `BleedBoxColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `CacheSizeProperty` | `int` | `TsgcWpfPDFViewer` |
| `CropBoxColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `DocumentProperty` | `TsgcPDFDocument` | `TsgcWpfPDFViewer` |
| `MeasureModeProperty` | `bool` | `TsgcWpfPDFViewer` |
| `MeasureUnitProperty` | `TsgcPDFMeasureUnit` | `TsgcWpfPDFViewer` |
| `MediaBoxColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `OpenLinksInBrowserProperty` | `bool` | `TsgcWpfPDFViewer` |
| `OverprintPreviewProperty` | `bool` | `TsgcWpfPDFViewer` |
| `PageBoxProperty` | `TsgcPDFPageBox` | `TsgcWpfPDFViewer` |
| `PageCountProperty` | `int` | `TsgcWpfPDFViewer` |
| `PageGapProperty` | `int` | `TsgcWpfPDFViewer` |
| `PageIndexProperty` | `int` | `TsgcWpfPDFViewer` |
| `RenderThreadingProperty` | `TsgcPDFViewRenderThreading` | `TsgcWpfPDFViewer` |
| `SearchColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `SearchCurrentColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `SelectionColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `SelectionModeProperty` | `TsgcPDFViewerSelectionMode` | `TsgcWpfPDFViewer` |
| `ShowPageBoxHintsProperty` | `bool` | `TsgcWpfPDFViewer` |
| `ShowPageBoxesProperty` | `TsgcPDFPageBoxes` | `TsgcWpfPDFViewer` |
| `ShowPageShadowProperty` | `bool` | `TsgcWpfPDFViewer` |
| `SourceProperty` | `string` | `TsgcWpfPDFViewer` |
| `TrimBoxColorProperty` | `Color` | `TsgcWpfPDFViewer` |
| `UseUIThemeProperty` | `bool` | `TsgcWpfPDFViewer` |
| `ViewModeProperty` | `TsgcPDFViewerViewMode` | `TsgcWpfPDFViewer` |
| `ViewRotationProperty` | `TsgcPDFViewerRotation` | `TsgcWpfPDFViewer` |
| `ZoomModeProperty` | `TsgcPDFViewerZoomMode` | `TsgcWpfPDFViewer` |
| `ZoomProperty` | `double` | `TsgcWpfPDFViewer` |

## Properties

| Property | Type |
| --- | --- |
| `Color ArtBoxColor { get; set; }` | `Color` |
| `Color BleedBoxColor { get; set; }` | `Color` |
| `int CacheSize { get; set; }` | `int` |
| `TsgcPDFViewCore Core { get; }` | [TsgcPDFViewCore](../types/TsgcPDFViewCore.md) |
| `Color CropBoxColor { get; set; }` | `Color` |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` |
| `bool HasSelection { get; }` | `bool` |
| `bool MeasureMode { get; set; }` | `bool` |
| `TsgcPDFMeasureUnit MeasureUnit { get; set; }` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) |
| `Color MediaBoxColor { get; set; }` | `Color` |
| `bool OpenLinksInBrowser { get; set; }` | `bool` |
| `bool OverprintPreview { get; set; }` | `bool` |
| `TsgcPDFPageBox PageBox { get; set; }` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) |
| `int PageCount { get; }` | `int` |
| `int PageGap { get; set; }` | `int` |
| `int PageIndex { get; set; }` | `int` |
| `string Password { get; set; }` | `string` |
| `TsgcPDFViewRenderThreading RenderThreading { get; set; }` | [TsgcPDFViewRenderThreading](../types/TsgcPDFViewRenderThreading.md) |
| `Color SearchColor { get; set; }` | `Color` |
| `Color SearchCurrentColor { get; set; }` | `Color` |
| `int SearchIndex { get; }` | `int` |
| `int SearchResults { get; }` | `int` |
| `string SelectedText { get; }` | `string` |
| `Color SelectionColor { get; set; }` | `Color` |
| `TsgcPDFViewerSelectionMode SelectionMode { get; set; }` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) |
| `bool ShowPageBoxHints { get; set; }` | `bool` |
| `TsgcPDFPageBoxes ShowPageBoxes { get; set; }` | [TsgcPDFPageBoxes](../types/TsgcPDFPageBoxes.md) |
| `bool ShowPageShadow { get; set; }` | `bool` |
| `string Source { get; set; }` | `string` |
| `Color TrimBoxColor { get; set; }` | `Color` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerViewMode ViewMode { get; set; }` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) |
| `TsgcPDFViewerRotation ViewRotation { get; set; }` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFViewerZoomMode ZoomMode { get; set; }` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnDocumentChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnLayerChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnLinkClick` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) |
| `OnLoadProgress` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) |
| `OnMarqueeZoom` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) |
| `OnMeasure` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) |
| `OnPageBoxHint` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) |
| `OnPageChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnPageMouseDown` | [TsgcPDFViewPageMouseDownEvent](../types/TsgcPDFViewPageMouseDownEvent.md) |
| `OnPageMouseMove` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) |
| `OnPaintPage` | [TsgcWpfPDFViewerPaintPageEvent](../types/TsgcWpfPDFViewerPaintPageEvent.md) |
| `OnRenderProgress` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) |
| `OnSearchProgress` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) |
| `OnZoomChange` | [TNotifyEvent](../types/TNotifyEvent.md) |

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
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `bool FindText(string AText, bool ACaseSensitive, bool AWholeWord, bool ABackward)` | `bool` |
| `void FirstPage()` | `void` |
| `void GetLayers(TsgcStringList AList)` | `void` |
| `TsgcPDFViewRect GetPageRect(int APageIndex)` | [TsgcPDFViewRect](../types/TsgcPDFViewRect.md) |
| `TsgcPDFViewerSearchMatch GetSearchMatch(int AIndex)` | [TsgcPDFViewerSearchMatch](../types/TsgcPDFViewerSearchMatch.md) |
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
| `bool PrintDialog(string ATitle)` | `bool` |
| `void RefreshLayout()` | `void` |
| `TsgcPDFViewPageBitmap RenderPageBitmap(int APageIndex, double AZoomPercent, int ADPI)` | [TsgcPDFViewPageBitmap](../types/TsgcPDFViewPageBitmap.md) |
| `void RenderVisiblePages()` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void SelectAll()` | `void` |
| `void SelectPage(int APageIndex)` | `void` |
| `void SelectText(int APageIndex, int AFirstChar, int ACharCount)` | `void` |
| `void SetLayerVisible(string AName, bool AVisible)` | `void` |
| `void SetLayerVisible(int AObjectNumber, bool AVisible)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |
| `void ZoomToRect(int APageIndex, TsgcPDFRect ARect)` | `void` |

