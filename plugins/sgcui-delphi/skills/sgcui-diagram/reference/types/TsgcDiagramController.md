# TsgcDiagramController

kind: class
unit: sgcDiagram_Controller

## Properties

| Delphi | Type |
| --- | --- |
| `Guides[aIndex: Integer]: TsgcDiagramGuide (read-only)` | [TsgcDiagramGuide](./TsgcDiagramGuide.md) |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Host: IsgcDiagramHost` | [IsgcDiagramHost](./IsgcDiagramHost.md) |
| `Painter: TsgcDiagramPainter (read-only)` | [TsgcDiagramPainter](./TsgcDiagramPainter.md) |
| `ViewCache: TsgcDiagramViewCache (read-only)` | [TsgcDiagramViewCache](./TsgcDiagramViewCache.md) |
| `State: TsgcDiagramState (read-only)` | [TsgcDiagramState](./TsgcDiagramState.md) |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](./TsgcDiagramTool.md) |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) |
| `ShapeWidth: Double` | `Double` |
| `ShapeHeight: Double` | `Double` |
| `ShapeStencilId: string` | `string` |
| `AlignToPrimary: Boolean` | `Boolean` |
| `DragConnectors: TList (read-only)` | `TList` |
| `DragRouteBudget: Double (read-only)` | `Double` |
| `DragRouteSkips: Integer (read-only)` | `Integer` |
| `ReadOnly: Boolean` | `Boolean` |
| `SnapToGrid: Boolean` | `Boolean` |
| `SnapToGuides: Boolean` | `Boolean` |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](./TsgcDiagramShowPorts.md) |
| `ShowGrid: Boolean` | `Boolean` |
| `PlainDetail: Boolean` | `Boolean` |
| `PlainDetailTextSize: Integer` | `Integer` |
| `Zoom: Double` | `Double` |
| `MinZoom: Double` | `Double` |
| `MaxZoom: Double` | `Double` |
| `OffsetX: Double` | `Double` |
| `OffsetY: Double` | `Double` |
| `Cursor: TsgcDiagramCursor (read-only)` | [TsgcDiagramCursor](./TsgcDiagramCursor.md) |
| `HoverItem: TsgcDiagramItem (read-only)` | [TsgcDiagramItem](./TsgcDiagramItem.md) |
| `EditingNode: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) |
| `BandRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `GhostRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `DropContainer: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) |
| `ConnectTarget: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnConnecting: TsgcDiagramConnectingEvent` | [TsgcDiagramConnectingEvent](./TsgcDiagramConnectingEvent.md) |
| `OnConnected: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnItemClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnItemDblClick: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnHover: TsgcDiagramItemEvent` | [TsgcDiagramItemEvent](./TsgcDiagramItemEvent.md) |
| `OnTextEditing: TsgcDiagramTextEditingEvent` | [TsgcDiagramTextEditingEvent](./TsgcDiagramTextEditingEvent.md) |
| `OnTextEdited: TsgcDiagramNodeEvent` | [TsgcDiagramNodeEvent](./TsgcDiagramNodeEvent.md) |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Viewport: TsgcDiagramViewport;
function ScreenToDiagram(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
function DiagramToScreen(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
procedure ScrollBy(const aDX, aDY: Double);
procedure ZoomAt(const aZoom, aX, aY: Double; aInteractive: Boolean = False);
procedure ZoomToFit;
procedure ZoomToSelection;
procedure CenterOn(const aPoint: TsgcDiagramPoint);
function HitTest(const aX, aY: Double): TsgcDiagramHitInfo;
procedure MouseDown(aShift: TShiftState; const aX, aY: Double);
procedure MouseMove(aShift: TShiftState; const aX, aY: Double);
procedure MouseUp(aShift: TShiftState; const aX, aY: Double);
procedure MouseLeave;
function MouseWheel(aShift: TShiftState; aDelta: Integer; const aX, aY: Double): Boolean;
function KeyDown(aKey: Word; aShift: TShiftState): Boolean;
function KeyUp(aKey: Word; aShift: TShiftState): Boolean;
function KeyPress(aChar: Char): Boolean;
function DragEnter(const aPayload: string; const aX, aY: Double): Boolean;
procedure DragOver(const aX, aY: Double);
function DragDrop(const aX, aY: Double): Boolean;
procedure DragLeave;
procedure Cancel;
procedure Timer;
procedure DocumentChanged(aChanges: TsgcDiagramChanges; const aDirty: TsgcDiagramRect; aAll: Boolean);
procedure PaintContent(aCanvas: TsgcUICanvas);
procedure PaintContent(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; const aScale: Double);
procedure PaintOverlay(aCanvas: TsgcUICanvas);
procedure PaintFrame(aCanvas: TsgcUICanvas);
procedure PaintOverlay(aCanvas: TsgcUICanvas; const aScale: Double);
function EditText(aNode: TsgcDiagramNode): Boolean;
procedure EndTextEdit(aCommit: Boolean);
procedure Undo;
procedure Redo;
procedure CopyToClipboard;
procedure CutToClipboard;
procedure PasteFromClipboard;
procedure Duplicate;
procedure DeleteSelection;
procedure Nudge(const aDX, aDY: Double);
procedure SelectAll;
procedure GroupSelection;
procedure UngroupSelection;
procedure AlignSelection(aAlign: TsgcDiagramAlign);
procedure DistributeSelection(aHorizontal, aBySpacing: Boolean);
procedure MakeSameSize(aWidth, aHeight: Boolean);
procedure BringToFront;
procedure SendToBack;
procedure BringForward;
procedure SendBackward;
procedure FlipHorizontal;
procedure FlipVertical;
function AddLane(aPool: TsgcDiagramNode; aIndex: Integer = -1): TsgcDiagramNode;
function RemoveLane(aLane: TsgcDiagramNode; aMoveChildren: Boolean = True): Boolean;
procedure ApplyLineStyle(const aName: string);
function GuideCount: Integer;
```

