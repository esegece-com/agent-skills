# TsgcPDFViewerControl

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` |
| `Editor: TWinControl (read-only)` | `TWinControl` | `__property TWinControl * Editor /* read-only */;` |
| `SelectedText: WideString (read-only)` | `WideString` | `__property WideString SelectedText /* read-only */;` |
| `HasSelection: Boolean (read-only)` | `Boolean` | `__property bool HasSelection /* read-only */;` |
| `SearchResults: Integer (read-only)` | `Integer` | `__property int SearchResults /* read-only */;` |
| `SearchIndex: Integer (read-only)` | `Integer` | `__property int SearchIndex /* read-only */;` |
| `PageCount: Integer (read-only)` | `Integer` | `__property int PageCount /* read-only */;` |
| `Scale: Double (read-only)` | `Double` | `__property double Scale /* read-only */;` |
| `ScrollX: Integer (read-only)` | `Integer` | `__property int ScrollX /* read-only */;` |
| `ScrollY: Integer (read-only)` | `Integer` | `__property int ScrollY /* read-only */;` |
| `DocumentWidth: Integer (read-only)` | `Integer` | `__property int DocumentWidth /* read-only */;` |
| `DocumentHeight: Integer (read-only)` | `Integer` | `__property int DocumentHeight /* read-only */;` |
| `MeasureStart: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureStart /* read-only */;` |
| `MeasureEnd: TsgcPDFMeasurePoint (read-only)` | [TsgcPDFMeasurePoint](../types/TsgcPDFMeasurePoint.md) | `__property TsgcPDFMeasurePoint MeasureEnd /* read-only */;` |
| `MeasurePageIndex: Integer (read-only)` | `Integer` | `__property int MeasurePageIndex /* read-only */;` |
| `RendererClass: TsgcPDFRendererGDIClass` | [TsgcPDFRendererGDIClass](../types/TsgcPDFRendererGDIClass.md) | `__property TsgcPDFRendererGDIClass RendererClass;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` |
| `FileName: string` | `string` | `__property UnicodeString FileName;` |
| `PageIndex: Integer` | `Integer` | `__property int PageIndex;` |
| `Zoom: Double` | `Double` | `__property double Zoom;` |
| `ZoomMode: TsgcPDFViewerZoomMode` | [TsgcPDFViewerZoomMode](../types/TsgcPDFViewerZoomMode.md) | `__property TsgcPDFViewerZoomMode ZoomMode;` |
| `ViewRotation: TsgcPDFViewerRotation` | [TsgcPDFViewerRotation](../types/TsgcPDFViewerRotation.md) | `__property TsgcPDFViewerRotation ViewRotation;` |
| `ViewMode: TsgcPDFViewerViewMode` | [TsgcPDFViewerViewMode](../types/TsgcPDFViewerViewMode.md) | `__property TsgcPDFViewerViewMode ViewMode;` |
| `PageGap: Integer` | `Integer` | `__property int PageGap;` |
| `BackgroundColor: TColor` | `TColor` | `__property TColor BackgroundColor;` |
| `ShowPageShadow: Boolean` | `Boolean` | `__property bool ShowPageShadow;` |
| `PageBox: TsgcPDFPageBox` | [TsgcPDFPageBox](../types/TsgcPDFPageBox.md) | `__property TsgcPDFPageBox PageBox;` |
| `ShowPageBoxes: TsgcPDFPageBoxes` | `TsgcPDFPageBoxes` | `__property TsgcPDFPageBoxes ShowPageBoxes;` |
| `OverprintPreview: Boolean` | `Boolean` | `__property bool OverprintPreview;` |
| `MediaBoxColor: TColor` | `TColor` | `__property TColor MediaBoxColor;` |
| `CropBoxColor: TColor` | `TColor` | `__property TColor CropBoxColor;` |
| `BleedBoxColor: TColor` | `TColor` | `__property TColor BleedBoxColor;` |
| `TrimBoxColor: TColor` | `TColor` | `__property TColor TrimBoxColor;` |
| `ArtBoxColor: TColor` | `TColor` | `__property TColor ArtBoxColor;` |
| `MeasureUnit: TsgcPDFMeasureUnit` | [TsgcPDFMeasureUnit](../types/TsgcPDFMeasureUnit.md) | `__property TsgcPDFMeasureUnit MeasureUnit;` |
| `MeasureMode: Boolean` | `Boolean` | `__property bool MeasureMode;` |
| `ShowPageBoxHints: Boolean` | `Boolean` | `__property bool ShowPageBoxHints;` |
| `CacheSize: Integer` | `Integer` | `__property int CacheSize;` |
| `OpenLinksInBrowser: Boolean` | `Boolean` | `__property bool OpenLinksInBrowser;` |
| `SelectionMode: TsgcPDFViewerSelectionMode` | [TsgcPDFViewerSelectionMode](../types/TsgcPDFViewerSelectionMode.md) | `__property TsgcPDFViewerSelectionMode SelectionMode;` |
| `SelectionColor: TColor` | `TColor` | `__property TColor SelectionColor;` |
| `SearchColor: TColor` | `TColor` | `__property TColor SearchColor;` |
| `SearchCurrentColor: TColor` | `TColor` | `__property TColor SearchCurrentColor;` |
| `FormFilling: Boolean` | `Boolean` | `__property bool FormFilling;` |
| `AnnotationEditing: Boolean` | `Boolean` | `__property bool AnnotationEditing;` |
| `AnnotationTool: TsgcPDFViewerAnnotationTool` | [TsgcPDFViewerAnnotationTool](../types/TsgcPDFViewerAnnotationTool.md) | `__property TsgcPDFViewerAnnotationTool AnnotationTool;` |
| `AnnotationAuthor: string` | `string` | `__property UnicodeString AnnotationAuthor;` |
| `AnnotationColor: TColor` | `TColor` | `__property TColor AnnotationColor;` |
| `AnnotationStampName: string` | `string` | `__property UnicodeString AnnotationStampName;` |
| `ShowAnnotationPopups: Boolean` | `Boolean` | `__property bool ShowAnnotationPopups;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` |
| `OnPageMouseDown: TsgcPDFViewerPageMouseDownEvent` | [TsgcPDFViewerPageMouseDownEvent](../types/TsgcPDFViewerPageMouseDownEvent.md) | `__property TsgcPDFViewerPageMouseDownEvent OnPageMouseDown;` |
| `OnPageMouseMove: TsgcPDFViewerPageMouseMoveEvent` | [TsgcPDFViewerPageMouseMoveEvent](../types/TsgcPDFViewerPageMouseMoveEvent.md) | `__property TsgcPDFViewerPageMouseMoveEvent OnPageMouseMove;` |
| `OnPaintPage: TsgcPDFViewerPaintPageEvent` | [TsgcPDFViewerPaintPageEvent](../types/TsgcPDFViewerPaintPageEvent.md) | `__property TsgcPDFViewerPaintPageEvent OnPaintPage;` |
| `OnMeasure: TsgcPDFViewerMeasureEvent` | [TsgcPDFViewerMeasureEvent](../types/TsgcPDFViewerMeasureEvent.md) | `__property TsgcPDFViewerMeasureEvent OnMeasure;` |
| `OnPageBoxHint: TsgcPDFViewerPageBoxHintEvent` | [TsgcPDFViewerPageBoxHintEvent](../types/TsgcPDFViewerPageBoxHintEvent.md) | `__property TsgcPDFViewerPageBoxHintEvent OnPageBoxHint;` |
| `OnPageChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnPageChange;` |
| `OnLayerChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayerChange;` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` |
| `OnMarqueeZoom: TsgcPDFViewerMarqueeZoomEvent` | [TsgcPDFViewerMarqueeZoomEvent](../types/TsgcPDFViewerMarqueeZoomEvent.md) | `__property TsgcPDFViewerMarqueeZoomEvent OnMarqueeZoom;` |
| `OnSearchProgress: TsgcPDFViewerSearchProgressEvent` | [TsgcPDFViewerSearchProgressEvent](../types/TsgcPDFViewerSearchProgressEvent.md) | `__property TsgcPDFViewerSearchProgressEvent OnSearchProgress;` |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` |
| `OnRenderProgress: TsgcPDFViewerRenderProgressEvent` | [TsgcPDFViewerRenderProgressEvent](../types/TsgcPDFViewerRenderProgressEvent.md) | `__property TsgcPDFViewerRenderProgressEvent OnRenderProgress;` |
| `OnFieldChange: TsgcPDFViewerFieldChangeEvent` | [TsgcPDFViewerFieldChangeEvent](../types/TsgcPDFViewerFieldChangeEvent.md) | `__property TsgcPDFViewerFieldChangeEvent OnFieldChange;` |
| `OnLinkClick: TsgcPDFViewerLinkClickEvent` | [TsgcPDFViewerLinkClickEvent](../types/TsgcPDFViewerLinkClickEvent.md) | `__property TsgcPDFViewerLinkClickEvent OnLinkClick;` |
| `OnAnnotationClick: TsgcPDFViewerAnnotationClickEvent` | [TsgcPDFViewerAnnotationClickEvent](../types/TsgcPDFViewerAnnotationClickEvent.md) | `__property TsgcPDFViewerAnnotationClickEvent OnAnnotationClick;` |
| `OnAnnotationSelect: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationSelect;` |
| `OnAnnotationAdd: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationAdd;` |
| `OnAnnotationChange: TsgcPDFViewerAnnotationEvent` | [TsgcPDFViewerAnnotationEvent](../types/TsgcPDFViewerAnnotationEvent.md) | `__property TsgcPDFViewerAnnotationEvent OnAnnotationChange;` |
| `OnAnnotationDelete: TsgcPDFViewerAnnotationDeleteEvent` | [TsgcPDFViewerAnnotationDeleteEvent](../types/TsgcPDFViewerAnnotationDeleteEvent.md) | `__property TsgcPDFViewerAnnotationDeleteEvent OnAnnotationDelete;` |

## Methods

Delphi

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
procedure SetLayerVisible(const AName: string; AVisible: Boolean);
function LayerVisible(const AName: string): Boolean;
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

C++Builder

```cpp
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
void __fastcall RenderPageToBitmap(int APageIndex, TBitmap * ABitmap, double AZoomPercent = 100, int ADPI = 0);
void __fastcall RenderVisiblePages();
void __fastcall ClearCache();
void __fastcall RefreshLayout();
void __fastcall RotateLeft();
void __fastcall RotateRight();
void __fastcall GetLayers(TStrings * AList);
void __fastcall SetLayerVisible(const UnicodeString AName, bool AVisible);
bool __fastcall LayerVisible(const UnicodeString AName);
bool __fastcall DeviceToPage(int X, int Y, int &APageIndex, double &APDFX, double &APDFY);
TPoint __fastcall PageToDevice(int APageIndex, double APDFX, double APDFY);
double __fastcall PointsToUnit(double AValue, double AUserUnit = 1);
UnicodeString __fastcall MeasureUnitName();
UnicodeString __fastcall PageBoxHint(int APageIndex, double X, double Y);
void __fastcall ClearMeasure();
TRect __fastcall GetPageRect(int APageIndex);
int __fastcall PageRotation(int APageIndex);
int __fastcall CachedPageCount();
TsgcPDFTextExtractor * __fastcall PageText(int APageIndex);
void __fastcall SelectText(int APageIndex, int AFirstChar, int ACharCount);
void __fastcall SelectPage(int APageIndex);
void __fastcall SelectAll();
void __fastcall ClearSelection();
void __fastcall CopyToClipboard();
bool __fastcall FindText(const WideString AText, bool ACaseSensitive = False, bool AWholeWord = False, bool ABackward = False);
bool __fastcall FindNext();
bool __fastcall FindPrevious();
void __fastcall ClearSearch();
TsgcPDFViewerSearchMatch __fastcall GetSearchMatch(int AIndex);
int __fastcall WidgetCount();
TsgcPDFViewerWidget * __fastcall GetWidget(int AIndex);
void __fastcall EditWidget(TsgcPDFViewerWidget * AWidget);
TsgcPDFAnnotation * __fastcall AnnotationAt(int X, int Y);
void __fastcall SelectAnnotation(TsgcPDFAnnotation * AAnnotation);
bool __fastcall DeleteSelectedAnnotation();
void __fastcall ShowAnnotationPopup(TsgcPDFAnnotation * AAnnotation);
void __fastcall CloseAnnotationPopup();
void __fastcall GotoAnnotation(TsgcPDFAnnotation * AAnnotation);
void __fastcall AnnotationsChanged();
```

