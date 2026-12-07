# TsgcFMXDiagramView

kind: class
unit: sgcDiagram_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `MindMap: TsgcDiagramMindMap (read-only)` | [TsgcDiagramMindMap](./TsgcDiagramMindMap.md) |
| `Ruler: TsgcDiagramRulerModel (read-only)` | [TsgcDiagramRulerModel](./TsgcDiagramRulerModel.md) |
| `Controller: TsgcDiagramController (read-only)` | [TsgcDiagramController](./TsgcDiagramController.md) |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `CanFocus` |  |
| `ClipChildren: Boolean` | `Boolean` |
| `Cursor: TCursor` | `TCursor` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `HitTest` |  |
| `Margins` |  |
| `Opacity` |  |
| `Padding` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Diagram: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](./TsgcDiagramTool.md) |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) |
| `ReadOnly: Boolean` | `Boolean` |
| `MinZoom: Double` | `Double` |
| `MaxZoom: Double` | `Double` |
| `Zoom: Double` | `Double` |
| `ShowGrid: Boolean` | `Boolean` |
| `SnapToGrid: Boolean` | `Boolean` |
| `SnapToGuides: Boolean` | `Boolean` |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](./TsgcDiagramShowPorts.md) |
| `PlainDetail: Boolean` | `Boolean` |
| `PlainDetailTextSize: Integer` | `Integer` |
| `ShowRulers: Boolean` | `Boolean` |
| `RulerUnits: TsgcDiagramRulerUnits` | [TsgcDiagramRulerUnits](./TsgcDiagramRulerUnits.md) |
| `MindMapMode: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `FontFile: string` | `string` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `MaxFPS: Integer` | `Integer` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcDiagramChangeEvent` | [TsgcDiagramChangeEvent](./TsgcDiagramChangeEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnItemDblClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnHover: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnConnecting: TsgcDiagramConnectingEvent` | [TsgcDiagramConnectingEvent](./TsgcDiagramConnectingEvent.md) |
| `OnConnected: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnDrawNode: TsgcDiagramDrawNodeEvent` | [TsgcDiagramDrawNodeEvent](./TsgcDiagramDrawNodeEvent.md) |
| `OnTextEditing: TsgcDiagramTextEditingEvent` | [TsgcDiagramTextEditingEvent](./TsgcDiagramTextEditingEvent.md) |
| `OnTextEdited: TsgcDiagramNodeEvent` | [TsgcDiagramNodeEvent](./TsgcDiagramNodeEvent.md) |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |

## Methods

```pascal
function AnnounceCommand(aCommand: TsgcDiagramAccCommand; aCount: Integer): Boolean;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat = dgfAuto): TsgcDiagramImportResult;
function ImportFromFile(const aFileName: string; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function ImportFromStream(aStream: TStream; aFormat: TsgcDiagramImportFormat; const aOptions: TsgcDiagramImportOptions): TsgcDiagramImportResult;
function AddPool(const aX, aY: Double; aLanes: Integer; aVertical: Boolean): TsgcDiagramNode;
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
procedure SaveToPNG(aStream: TStream; const aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; const aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; const aScale: Double = 1);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

