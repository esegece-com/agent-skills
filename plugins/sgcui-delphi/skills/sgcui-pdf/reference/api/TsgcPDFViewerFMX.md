# TsgcPDFViewerFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `ScrollX: Single (read-only)` | `Single` | `__property float ScrollX /* read-only */;` |
| `ScrollY: Single (read-only)` | `Single` | `__property float ScrollY /* read-only */;` |
| `ContentWidth: Single (read-only)` | `Single` | `__property float ContentWidth /* read-only */;` |
| `ContentHeight: Single (read-only)` | `Single` | `__property float ContentHeight /* read-only */;` |
| `FileName: string (read-only)` | `string` | `__property UnicodeString FileName /* read-only */;` |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureStart /* read-only */;` |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureEnd /* read-only */;` |
| `MeasurePageIndex: Integer (read-only)` | `Integer` | `__property int MeasurePageIndex /* read-only */;` |
| `RendererClass: TsgcPDFRendererFMXClass` | [TsgcPDFRendererFMXClass](../types/TsgcPDFRendererFMXClass.md) | `__property TsgcPDFRendererFMXClass RendererClass;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `Padding` |  | `__property Padding;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` |
| `PageIndex: Integer` | `Integer` | `__property int PageIndex;` |
| `Zoom: Single` | `Single` | `__property float Zoom;` |
| `ZoomMode: TsgcPDFViewerFMXZoomMode` | [TsgcPDFViewerFMXZoomMode](../types/TsgcPDFViewerFMXZoomMode.md) | `__property TsgcPDFViewerFMXZoomMode ZoomMode;` |
| `ViewRotation: TsgcPDFViewerFMXRotation` | [TsgcPDFViewerFMXRotation](../types/TsgcPDFViewerFMXRotation.md) | `__property TsgcPDFViewerFMXRotation ViewRotation;` |
| `PageGap: Single` | `Single` | `__property float PageGap;` |
| `BackgroundColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BackgroundColor;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | `__property TsgcPDFPageBox PageBox;` |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` | `__property TsgcPDFPageBoxes ShowPageBoxes;` |
| `OverprintPreview: Boolean` | `Boolean` | `__property bool OverprintPreview;` |
| `MediaBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor MediaBoxColor;` |
| `CropBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor CropBoxColor;` |
| `BleedBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BleedBoxColor;` |
| `TrimBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor TrimBoxColor;` |
| `ArtBoxColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor ArtBoxColor;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | `__property TsgcPDFMeasureUnit MeasureUnit;` |
| `MeasureMode: Boolean` | `Boolean` | `__property bool MeasureMode;` |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | `__property TsgcPDFViewerSelectionMode SelectionMode;` |
| `ShowPageBoxHints: Boolean` | `Boolean` | `__property bool ShowPageBoxHints;` |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` |
| `AnnotationEditing: Boolean` | `Boolean` | `__property bool AnnotationEditing;` |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | `__property TsgcPDFViewerAnnotationTool AnnotationTool;` |
| `AnnotationAuthor: string` | `string` | `__property UnicodeString AnnotationAuthor;` |
| `AnnotationColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor AnnotationColor;` |
| `AnnotationStampName: string` | `string` | `__property UnicodeString AnnotationStampName;` |
| `ShowAnnotationPopups: Boolean` | `Boolean` | `__property bool ShowAnnotationPopups;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDragEnter` |  | `__property OnDragEnter;` |
| `OnDragLeave` |  | `__property OnDragLeave;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragEnd` |  | `__property OnDragEnd;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | `__property TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom;` |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) | `__property TsgcPDFViewerPageMouseDownEvent OnPageMouseDown;` |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | `__property TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove;` |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) | `__property TsgcPDFViewerPaintPageEvent OnPaintPage;` |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | `__property TsgcPDFViewerMeasureEvent OnMeasure;` |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | `__property TsgcPDFViewerPageBoxHintEvent OnPageBoxHint;` |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayerChange;` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` |
| `OnLinkClick: TsgcPDFViewerFMXLinkClickEvent` | [TsgcPDFViewerFMXLinkClickEvent](../types/TsgcPDFViewerFMXLinkClickEvent.md) | `__property TsgcPDFViewerFMXLinkClickEvent OnLinkClick;` |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | `__property TsgcPDFViewerAnnotationClickEvent OnAnnotationClick;` |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationSelect;` |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationAdd;` |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationChange;` |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | `__property TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete;` |

## Methods

Delphi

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
procedure SetLayerVisible(const AName: string; AVisible: Boolean);
function LayerVisible(const AName: string): Boolean;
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
```

C++Builder

```cpp
void __fastcall CMGesture(TGestureEventInfo &EventInfo);
void __fastcall LoadFromFile(const UnicodeString AFileName);
void __fastcall LoadFromStream(TStream * AStream);
void __fastcall Close();
void __fastcall GotoPage(int APageIndex);
void __fastcall NextPage();
void __fastcall PrevPage();
void __fastcall FirstPage();
void __fastcall LastPage();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall ZoomToRect(int APageIndex, const TsgcPDFRect &ARect);
void __fastcall Print(int AFromPage = 0, int AToPage = -1, const UnicodeString ATitle = '');
bool __fastcall PrintDialog(const UnicodeString ATitle = '');
void __fastcall ClearCache();
void __fastcall RefreshLayout();
void __fastcall RotateLeft();
void __fastcall RotateRight();
void __fastcall GetLayers(TStrings * AList);
void __fastcall SetLayerVisible(const UnicodeString AName, bool AVisible);
bool __fastcall LayerVisible(const UnicodeString AName);
void __fastcall SetScrollPosition(float AX, float AY);
TRectF __fastcall GetPageRect(int APageIndex);
bool __fastcall DeviceToPage(float X, float Y, int &APageIndex, double &APDFX, double &APDFY);
int __fastcall PageRotation(int APageIndex);
TPointF __fastcall PageToDevice(int APageIndex, double APDFX, double APDFY);
double __fastcall PointsToUnit(double AValue, double AUserUnit = 1);
UnicodeString __fastcall MeasureUnitName();
UnicodeString __fastcall PageBoxHint(int APageIndex, double X, double Y);
void __fastcall ClearMeasure();
int __fastcall CachedPageCount();
TsgcPDFAnnotation * __fastcall AnnotationAt(float X, float Y);
void __fastcall SelectAnnotation(TsgcPDFAnnotation * AAnnotation);
bool __fastcall DeleteSelectedAnnotation();
void __fastcall ShowAnnotationPopup(TsgcPDFAnnotation * AAnnotation);
void __fastcall CloseAnnotationPopup();
void __fastcall GotoAnnotation(TsgcPDFAnnotation * AAnnotation);
void __fastcall AnnotationsChanged();
```

