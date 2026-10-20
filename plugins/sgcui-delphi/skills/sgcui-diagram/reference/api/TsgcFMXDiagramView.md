# TsgcFMXDiagramView

unit: sgcDiagram_FMX

Add `sgcDiagram_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `MindMap: TsgcDiagramMindMap (read-only)` | [TsgcDiagramMindMap](../types/TsgcDiagramMindMap.md) | `__property TsgcDiagramMindMap * MindMap /* read-only */;` |
| `Ruler: TsgcDiagramRulerModel (read-only)` | [TsgcDiagramRulerModel](../types/TsgcDiagramRulerModel.md) | `__property TsgcDiagramRulerModel * Ruler /* read-only */;` |
| `Controller: TsgcDiagramController (read-only)` | [TsgcDiagramController](../types/TsgcDiagramController.md) | `__property TsgcDiagramController * Controller /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `Padding` |  | `__property Padding;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Diagram: TsgcDiagramDocument` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Diagram;` |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](../types/TsgcDiagramTool.md) | `__property TsgcDiagramTool Tool;` |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) | `__property TsgcDiagramShape ShapeTool;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `MinZoom: Double` | `Double` | `__property double MinZoom;` |
| `MaxZoom: Double` | `Double` | `__property double MaxZoom;` |
| `Zoom: Double` | `Double` | `__property double Zoom;` |
| `ShowGrid: Boolean` | `Boolean` | `__property bool ShowGrid;` |
| `SnapToGrid: Boolean` | `Boolean` | `__property bool SnapToGrid;` |
| `SnapToGuides: Boolean` | `Boolean` | `__property bool SnapToGuides;` |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](../types/TsgcDiagramShowPorts.md) | `__property TsgcDiagramShowPorts ShowPorts;` |
| `PlainDetail: Boolean` | `Boolean` | `__property bool PlainDetail;` |
| `PlainDetailTextSize: Integer` | `Integer` | `__property int PlainDetailTextSize;` |
| `ShowRulers: Boolean` | `Boolean` | `__property bool ShowRulers;` |
| `RulerUnits: TsgcDiagramRulerUnits` | [TsgcDiagramRulerUnits](../types/TsgcDiagramRulerUnits.md) | `__property TsgcDiagramRulerUnits RulerUnits;` |
| `MindMapMode: Boolean` | `Boolean` | `__property bool MindMapMode;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `FontFile: string` | `string` | `__property UnicodeString FontFile;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TsgcDiagramChangeEvent` | [TsgcDiagramChangeEvent](../types/TsgcDiagramChangeEvent.md) | `__property TsgcDiagramChangeEvent OnChange;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnItemClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnItemClick;` |
| `OnItemDblClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnItemDblClick;` |
| `OnHover: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnHover;` |
| `OnConnecting: TsgcDiagramConnectingEvent` | [TsgcDiagramConnectingEvent](../types/TsgcDiagramConnectingEvent.md) | `__property TsgcDiagramConnectingEvent OnConnecting;` |
| `OnConnected: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) | `__property TsgcDiagramItemEvent OnConnected;` |
| `OnDrawNode: TsgcDiagramDrawNodeEvent` | [TsgcDiagramDrawNodeEvent](../types/TsgcDiagramDrawNodeEvent.md) | `__property TsgcDiagramDrawNodeEvent OnDrawNode;` |
| `OnTextEditing: TsgcDiagramTextEditingEvent` | [TsgcDiagramTextEditingEvent](../types/TsgcDiagramTextEditingEvent.md) | `__property TsgcDiagramTextEditingEvent OnTextEditing;` |
| `OnTextEdited: TsgcDiagramNodeEvent` | [TsgcDiagramNodeEvent](../types/TsgcDiagramNodeEvent.md) | `__property TsgcDiagramNodeEvent OnTextEdited;` |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
function AnnounceCommand(aCommand: TsgcDiagramAccCommand; aCount: Integer): Boolean;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat = dgfAuto) : TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat = dgfAuto) : TsgcDiagramImportResult;
function AddPool(const aX, aY: Double; aLanes: Integer; aVertical: Boolean) : TsgcDiagramNode;
procedure DragEnter(const Data: TDragObject; const Point: TPointF);
procedure DragOver(const Data: TDragObject; const Point: TPointF; var Operation: TDragOperation);
procedure DragDrop(const Data: TDragObject; const Point: TPointF);
procedure DragLeave;
procedure ZoomToFit;
procedure ZoomToSelection;
procedure CenterOn(const aPoint: TsgcDiagramPoint);
function ScreenToDiagram(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
function DiagramToScreen(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
procedure Undo;
procedure Redo;
procedure CopyToClipboard;
procedure CutToClipboard;
procedure PasteFromClipboard;
procedure DeleteSelection;
function EditText(aNode: TsgcDiagramNode): Boolean;
procedure SaveToPNG(const aFileName: string; const aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; const aScale: Double = 1);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall AnnounceCommand(TsgcDiagramAccCommand aCommand, int aCount);
TsgcDiagramImportResult * __fastcall ImportFromFile(const UnicodeString aFileName, TsgcDiagramImportFormat aFormat = dgfAuto);
TsgcDiagramImportResult * __fastcall ImportFromStream(TStream * aStream, TsgcDiagramImportFormat aFormat = dgfAuto);
TsgcDiagramNode * __fastcall AddPool(const double aX, const double aY, int aLanes, bool aVertical);
void __fastcall DragEnter(TDragObject * const Data, const TPointF &Point);
void __fastcall DragOver(TDragObject * const Data, const TPointF &Point, TDragOperation &Operation);
void __fastcall DragDrop(TDragObject * const Data, const TPointF &Point);
void __fastcall DragLeave();
void __fastcall ZoomToFit();
void __fastcall ZoomToSelection();
void __fastcall CenterOn(const TsgcDiagramPoint &aPoint);
TsgcDiagramPoint __fastcall ScreenToDiagram(const TsgcDiagramPoint &aPoint);
TsgcDiagramPoint __fastcall DiagramToScreen(const TsgcDiagramPoint &aPoint);
void __fastcall Undo();
void __fastcall Redo();
void __fastcall CopyToClipboard();
void __fastcall CutToClipboard();
void __fastcall PasteFromClipboard();
void __fastcall DeleteSelection();
bool __fastcall EditText(TsgcDiagramNode * aNode);
void __fastcall SaveToPNG(const UnicodeString aFileName, const double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, const double aScale = 1);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

