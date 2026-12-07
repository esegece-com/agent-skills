# TsgcDiagramController

kind: class
unit: sgcDiagram_Controller

## Overview

TsgcDiagramController (unit sgcDiagram_Controller) is the framework neutral editing engine of the views: it turns pointer, keyboard, wheel and drag and drop input into changes of the document, keeps the zoom and scroll position, and paints through a TsgcDiagramPainter. Each view creates one and exposes it as its Controller property. Positions are in device pixels; the controller works in world units inside.

### Example

```pascal
uses
  sgcDiagram_Types, sgcDiagram_VCL;

procedure DuplicateAndShift(aView: TsgcVCLDiagramView);
begin
  if aView.Diagram.Selection.Count = 0 then
    Exit;
  aView.Controller.Duplicate;
  aView.Controller.Nudge(aView.Diagram.GridSize, aView.Diagram.GridSize);
end;

procedure SelectAndGroup(aView: TsgcVCLDiagramView);
begin
  aView.Controller.SelectAll;
  aView.Controller.GroupSelection;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Guides[aIndex: Integer]: TsgcDiagramGuide (read-only)` | [TsgcDiagramGuide](./TsgcDiagramGuide.md) |  |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) | The document, the hosting control (IsgcDiagramHost) and the painter. |
| `Host: IsgcDiagramHost` | [IsgcDiagramHost](./IsgcDiagramHost.md) | The document, the hosting control (IsgcDiagramHost) and the painter. |
| `Painter: TsgcDiagramPainter (read-only)` | [TsgcDiagramPainter](./TsgcDiagramPainter.md) | The document, the hosting control (IsgcDiagramHost) and the painter. |
| `ViewCache: TsgcDiagramViewCache (read-only)` | [TsgcDiagramViewCache](./TsgcDiagramViewCache.md) |  |
| `State: TsgcDiagramState (read-only)` | [TsgcDiagramState](./TsgcDiagramState.md) | The interaction in progress: dgiIdle, dgiMoving, dgiResizing and so on. |
| `Tool: TsgcDiagramTool` | [TsgcDiagramTool](./TsgcDiagramTool.md) | The active tool and the shape and default size the shape tool draws. |
| `ShapeTool: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) | The active tool and the shape and default size the shape tool draws. |
| `ShapeWidth: Double` | `Double` | The active tool and the shape and default size the shape tool draws. |
| `ShapeHeight: Double` | `Double` | The active tool and the shape and default size the shape tool draws. |
| `ShapeStencilId: string` | `string` |  |
| `AlignToPrimary: Boolean` | `Boolean` |  |
| `DragConnectors: TList (read-only)` | `TList` |  |
| `DragRouteBudget: Double (read-only)` | `Double` |  |
| `DragRouteSkips: Integer (read-only)` | `Integer` |  |
| `ReadOnly: Boolean` | `Boolean` | The options published by the views. |
| `SnapToGrid: Boolean` | `Boolean` | The options published by the views. |
| `SnapToGuides: Boolean` | `Boolean` | The options published by the views. |
| `ShowPorts: TsgcDiagramShowPorts` | [TsgcDiagramShowPorts](./TsgcDiagramShowPorts.md) | The options published by the views. |
| `ShowGrid: Boolean` | `Boolean` | The options published by the views. |
| `PlainDetail: Boolean` | `Boolean` |  |
| `PlainDetailTextSize: Integer` | `Integer` |  |
| `Zoom: Double` | `Double` | The view transform. |
| `MinZoom: Double` | `Double` | The view transform. |
| `MaxZoom: Double` | `Double` | The view transform. |
| `OffsetX: Double` | `Double` | The view transform. |
| `OffsetY: Double` | `Double` | The view transform. |
| `Cursor: TsgcDiagramCursor (read-only)` | [TsgcDiagramCursor](./TsgcDiagramCursor.md) |  |
| `HoverItem: TsgcDiagramItem (read-only)` | [TsgcDiagramItem](./TsgcDiagramItem.md) | The item under the pointer and the node whose text is being edited. |
| `EditingNode: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) | The item under the pointer and the node whose text is being edited. |
| `BandRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |  |
| `GhostRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |  |
| `DropContainer: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) |  |
| `ConnectTarget: TsgcDiagramNode (read-only)` | [TsgcDiagramNode](./TsgcDiagramNode.md) |  |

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

| Methods | Description |
| --- | --- |
| `Viewport` | The view transform. |
| `ScrollBy` | Zoom around a device point, scroll by device pixels. |
| `ZoomAt` | Zoom around a device point, scroll by device pixels. |
| `ZoomToFit` | As in the views. |
| `ZoomToSelection` | As in the views. |
| `CenterOn` | As in the views. |
| `Cancel` | Cancels the interaction in progress, as Esc does. |
| `EditText` | Open and close the text editor. |
| `EndTextEdit` | Open and close the text editor. |
| `Undo` | The edit commands. |
| `Redo` | The edit commands. |
| `CopyToClipboard` | The edit commands. |
| `CutToClipboard` | The edit commands. |
| `PasteFromClipboard` | The edit commands. |
| `Duplicate` | Select everything, duplicate the selection, move it by world units. |
| `DeleteSelection` | The edit commands. |
| `Nudge` | Select everything, duplicate the selection, move it by world units. |
| `SelectAll` | Select everything, duplicate the selection, move it by world units. |
| `GroupSelection` | Group or ungroup the selected nodes. |
| `UngroupSelection` | Group or ungroup the selected nodes. |

## Method details

### Viewport

The view transform.

```pascal
function Viewport: TsgcDiagramViewport;
```

```cpp
TsgcDiagramViewport __fastcall Viewport();
```

### ScrollBy

Zoom around a device point, scroll by device pixels.

```pascal
procedure ScrollBy(const aDX, aDY: Double);
```

```cpp
void __fastcall ScrollBy(const double aDX, const double aDY);
```

### ZoomAt

Zoom around a device point, scroll by device pixels.

```pascal
procedure ZoomAt(const aZoom, aX, aY: Double; aInteractive: Boolean = False);
```

```cpp
void __fastcall ZoomAt(const double aZoom, const double aX, const double aY, bool aInteractive = False);
```

### ZoomToFit

As in the views.

```pascal
procedure ZoomToFit;
```

```cpp
void __fastcall ZoomToFit();
```

### ZoomToSelection

As in the views.

```pascal
procedure ZoomToSelection;
```

```cpp
void __fastcall ZoomToSelection();
```

### CenterOn

As in the views.

```pascal
procedure CenterOn(const aPoint: TsgcDiagramPoint);
```

```cpp
void __fastcall CenterOn(const TsgcDiagramPoint &aPoint);
```

### Cancel

Cancels the interaction in progress, as Esc does.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

### EditText

Open and close the text editor.

```pascal
function EditText(aNode: TsgcDiagramNode): Boolean;
```

```cpp
bool __fastcall EditText(TsgcDiagramNode * aNode);
```

### EndTextEdit

Open and close the text editor.

```pascal
procedure EndTextEdit(aCommit: Boolean);
```

```cpp
void __fastcall EndTextEdit(bool aCommit);
```

### Undo

The edit commands.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

The edit commands.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CopyToClipboard

The edit commands.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### CutToClipboard

The edit commands.

```pascal
procedure CutToClipboard;
```

```cpp
void __fastcall CutToClipboard();
```

### PasteFromClipboard

The edit commands.

```pascal
procedure PasteFromClipboard;
```

```cpp
void __fastcall PasteFromClipboard();
```

### Duplicate

Select everything, duplicate the selection, move it by world units.

```pascal
procedure Duplicate;
```

```cpp
void __fastcall Duplicate();
```

### DeleteSelection

The edit commands.

```pascal
procedure DeleteSelection;
```

```cpp
void __fastcall DeleteSelection();
```

### Nudge

Select everything, duplicate the selection, move it by world units.

```pascal
procedure Nudge(const aDX, aDY: Double);
```

```cpp
void __fastcall Nudge(const double aDX, const double aDY);
```

### SelectAll

Select everything, duplicate the selection, move it by world units.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### GroupSelection

Group or ungroup the selected nodes.

```pascal
procedure GroupSelection;
```

```cpp
void __fastcall GroupSelection();
```

### UngroupSelection

Group or ungroup the selected nodes.

```pascal
procedure UngroupSelection;
```

```cpp
void __fastcall UngroupSelection();
```

