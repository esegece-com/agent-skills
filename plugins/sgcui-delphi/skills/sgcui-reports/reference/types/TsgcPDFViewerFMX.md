# TsgcPDFViewerFMX

kind: class
unit: sgcPDF_ViewerFMX

## Properties

| Delphi | Type |
| --- | --- |
| `SelectedText: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` |
| `HasSelection: Boolean (read-only)` | `Boolean` |
| `SelectedAnnotation: TsgcPDFAnnotation` | [TsgcPDFAnnotation](./TsgcPDFAnnotation.md) |
| `PageCount: Integer (read-only)` | `Integer` |
| `ScrollX: Single (read-only)` | `Single` |
| `ScrollY: Single (read-only)` | `Single` |
| `ContentWidth: Single (read-only)` | `Single` |
| `ContentHeight: Single (read-only)` | `Single` |
| `FileName: string (read-only)` | `string` |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](./TsgcPDFMeasurePoint.md) |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](./TsgcPDFMeasurePoint.md) |
| `MeasurePageIndex: Integer (read-only)` | `Integer` |
| `SearchResults: Integer (read-only)` | `Integer` |
| `SearchIndex: Integer (read-only)` | `Integer` |
| `RendererClass: TsgcPDFRendererFMXClass` | [TsgcPDFRendererFMXClass](./TsgcPDFRendererFMXClass.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `DragMode: TDragMode` | `TDragMode` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `Margins` |  |
| `Padding` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](./TsgcPDFDocument.md) |
| `PageIndex: Integer` | `Integer` |
| `Zoom: Single` | `Single` |
| `ZoomMode: TsgcPDFViewerFMXZoomMode` | [TsgcPDFViewerFMXZoomMode](./TsgcPDFViewerFMXZoomMode.md) |
| `ViewMode: TsgcPDFViewerFMXViewMode` | [TsgcPDFViewerFMXViewMode](./TsgcPDFViewerFMXViewMode.md) |
| `ViewRotation: TsgcPDFViewerFMXRotation` | [TsgcPDFViewerFMXRotation](./TsgcPDFViewerFMXRotation.md) |
| `PageGap: Single` | `Single` |
| `BackgroundColor: TAlphaColor` | `TAlphaColor` |
| `UseUITheme: Boolean` | `Boolean` |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](./TsgcPDFPageBox.md) |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` |
| `OverprintPreview: Boolean` | `Boolean` |
| `MediaBoxColor: TAlphaColor` | `TAlphaColor` |
| `CropBoxColor: TAlphaColor` | `TAlphaColor` |
| `BleedBoxColor: TAlphaColor` | `TAlphaColor` |
| `TrimBoxColor: TAlphaColor` | `TAlphaColor` |
| `ArtBoxColor: TAlphaColor` | `TAlphaColor` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](./TsgcPDFMeasureUnit.md) |
| `MeasureMode: Boolean` | `Boolean` |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](./TsgcPDFViewerSelectionMode.md) |
| `SearchColor: TAlphaColor` | `TAlphaColor` |
| `SearchCurrentColor: TAlphaColor` | `TAlphaColor` |
| `SelectionColor: TAlphaColor` | `TAlphaColor` |
| `TextSelection: Boolean` | `Boolean` |
| `ShowPageBoxHints: Boolean` | `Boolean` |
| `CacheSize: Integer` | `Integer` |
| `AnnotationEditing: Boolean` | `Boolean` |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](./TsgcPDFViewerAnnotationTool.md) |
| `AnnotationAuthor: string` | `string` |
| `AnnotationColor: TAlphaColor` | `TAlphaColor` |
| `AnnotationStampName: string` | `string` |
| `ShowAnnotationPopups: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDragEnter` |  |
| `OnDragLeave` |  |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` |
| `OnDragEnd` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](./TsgcPDFViewerMarqueeZoomEvent.md) |
| `OnSearchProgress: TsgcPDFViewerSearchProgressEvent` | [TsgcPDFViewerSearchProgressEvent](./TsgcPDFViewerSearchProgressEvent.md) |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](./TsgcPDFViewerPageMouseDownEvent.md) |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](./TsgcPDFViewerPageMouseMoveEvent.md) |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](./TsgcPDFViewerPaintPageEvent.md) |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](./TsgcPDFViewerMeasureEvent.md) |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](./TsgcPDFViewerPageBoxHintEvent.md) |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](./TsgcPDFLoadProgressEvent.md) |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](./TsgcPDFViewerRenderProgressEvent.md) |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |
| `OnLinkClick: TsgcPDFViewerFMXLinkClickEvent` | [TsgcPDFViewerFMXLinkClickEvent](./TsgcPDFViewerFMXLinkClickEvent.md) |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](./TsgcPDFViewerAnnotationClickEvent.md) |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](./TsgcPDFViewerAnnotationDeleteEvent.md) |

## Methods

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

