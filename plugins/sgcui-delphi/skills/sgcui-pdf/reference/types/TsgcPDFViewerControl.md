# TsgcPDFViewerControl

kind: class
unit: sgcPDF_ViewerVCL

## Properties

| Delphi | Type |
| --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](./TsgcPDFAnnotation.md) |
| `Editor: TWinControl (read-only)` | `TWinControl` |
| `SelectedText: WideString (read-only)` | `WideString` |
| `HasSelection: Boolean (read-only)` | `Boolean` |
| `SearchResults: Integer (read-only)` | `Integer` |
| `SearchIndex: Integer (read-only)` | `Integer` |
| `PageCount: Integer (read-only)` | `Integer` |
| `Scale: Double (read-only)` | `Double` |
| `ScrollX: Integer (read-only)` | `Integer` |
| `ScrollY: Integer (read-only)` | `Integer` |
| `DocumentWidth: Integer (read-only)` | `Integer` |
| `DocumentHeight: Integer (read-only)` | `Integer` |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](./TsgcPDFMeasurePoint.md) |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](./TsgcPDFMeasurePoint.md) |
| `MeasurePageIndex: Integer (read-only)` | `Integer` |
| `RendererClass: TsgcPDFRendererGDIClass` | [TsgcPDFRendererGDIClass](./TsgcPDFRendererGDIClass.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Color` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `DragCursor: TCursor` | `TCursor` |
| `DragMode: TDragMode` | `TDragMode` |
| `Enabled: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](./TsgcPDFDocument.md) |
| `FileName: string` | `string` |
| `PageIndex: Integer` | `Integer` |
| `Zoom: Double` | `Double` |
| `ZoomMode: TsgcPDFViewerZoomMode` | [TsgcPDFViewerZoomMode](./TsgcPDFViewerZoomMode.md) |
| `ViewRotation: TsgcPDFViewerRotation` | [TsgcPDFViewerRotation](./TsgcPDFViewerRotation.md) |
| `ViewMode: TsgcPDFViewerViewMode` | [TsgcPDFViewerViewMode](./TsgcPDFViewerViewMode.md) |
| `PageGap: Integer` | `Integer` |
| `BackgroundColor: TColor` | `TColor` |
| `ShowPageShadow: Boolean` | `Boolean` |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](./TsgcPDFPageBox.md) |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` |
| `OverprintPreview: Boolean` | `Boolean` |
| `MediaBoxColor: TColor` | `TColor` |
| `CropBoxColor: TColor` | `TColor` |
| `BleedBoxColor: TColor` | `TColor` |
| `TrimBoxColor: TColor` | `TColor` |
| `ArtBoxColor: TColor` | `TColor` |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](./TsgcPDFMeasureUnit.md) |
| `MeasureMode: Boolean` | `Boolean` |
| `ShowPageBoxHints: Boolean` | `Boolean` |
| `CacheSize: Integer` | `Integer` |
| `OpenLinksInBrowser: Boolean` | `Boolean` |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](./TsgcPDFViewerSelectionMode.md) |
| `SelectionColor: TColor` | `TColor` |
| `SearchColor: TColor` | `TColor` |
| `SearchCurrentColor: TColor` | `TColor` |
| `FormFilling: Boolean` | `Boolean` |
| `AnnotationEditing: Boolean` | `Boolean` |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](./TsgcPDFViewerAnnotationTool.md) |
| `AnnotationAuthor: string` | `string` |
| `AnnotationColor: TColor` | `TColor` |
| `AnnotationStampName: string` | `string` |
| `ShowAnnotationPopups: Boolean` | `Boolean` |
| `UseUITheme: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](./TsgcPDFViewerPageMouseDownEvent.md) |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](./TsgcPDFViewerPageMouseMoveEvent.md) |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](./TsgcPDFViewerPaintPageEvent.md) |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](./TsgcPDFViewerMeasureEvent.md) |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](./TsgcPDFViewerPageBoxHintEvent.md) |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](./TsgcPDFViewerMarqueeZoomEvent.md) |
| `OnSearchProgress: TsgcPDFViewerSearchProgressEvent` | [TsgcPDFViewerSearchProgressEvent](./TsgcPDFViewerSearchProgressEvent.md) |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](./TsgcPDFLoadProgressEvent.md) |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](./TsgcPDFViewerRenderProgressEvent.md) |
| `OnFieldChange: TsgcPDFViewerFieldChangeEvent` | [TsgcPDFViewerFieldChangeEvent](./TsgcPDFViewerFieldChangeEvent.md) |
| `OnLinkClick: TsgcPDFViewerLinkClickEvent` | [TsgcPDFViewerLinkClickEvent](./TsgcPDFViewerLinkClickEvent.md) |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](./TsgcPDFViewerAnnotationClickEvent.md) |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](./TsgcPDFViewerAnnotationEvent.md) |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](./TsgcPDFViewerAnnotationDeleteEvent.md) |

## Methods

```pascal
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
procedure RenderPageToBitmap(APageIndex: Integer; ABitmap: TBitmap; AZoomPercent: Double = 100; ADPI: Integer = 0);
procedure RenderVisiblePages;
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
function DeviceToPage(X, Y: Integer; out APageIndex: Integer; out APDFX, APDFY: Double): Boolean;
function PageToDevice(APageIndex: Integer; APDFX, APDFY: Double): TPoint;
function PointsToUnit(AValue: Double; AUserUnit: Double = 1): Double;
function MeasureUnitName: string;
function PageBoxHint(APageIndex: Integer; X, Y: Double): string;
procedure ClearMeasure;
function GetPageRect(APageIndex: Integer): TRect;
function PageRotation(APageIndex: Integer): Integer;
function CachedPageCount: Integer;
function PageText(APageIndex: Integer): TsgcPDFTextExtractor;
procedure SelectText(APageIndex, AFirstChar, ACharCount: Integer);
procedure SelectPage(APageIndex: Integer);
procedure SelectAll;
procedure ClearSelection;
procedure CopyToClipboard;
function FindText(const AText: WideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; ABackward: Boolean = False): Boolean;
function FindNext: Boolean;
function FindPrevious: Boolean;
procedure ClearSearch;
function GetSearchMatch(AIndex: Integer): TsgcPDFViewerSearchMatch;
function WidgetCount: Integer;
function GetWidget(AIndex: Integer): TsgcPDFViewerWidget;
procedure EditWidget(AWidget: TsgcPDFViewerWidget);
function AnnotationAt(X, Y: Integer): TsgcPDFAnnotation;
procedure SelectAnnotation(AAnnotation: TsgcPDFAnnotation);
function DeleteSelectedAnnotation: Boolean;
procedure ShowAnnotationPopup(AAnnotation: TsgcPDFAnnotation);
procedure CloseAnnotationPopup;
procedure GotoAnnotation(AAnnotation: TsgcPDFAnnotation);
procedure AnnotationsChanged;
```

