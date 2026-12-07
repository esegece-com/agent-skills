# TsgcDiagramDocument

kind: class
unit: sgcDiagram_Model

## Overview

TsgcDiagramDocument (unit sgcDiagram_Model) holds a diagram: its nodes, connectors, layers and images, the selection and the undo history. Every view shows one document, published as its Diagram property, and a document also works alone, without a view, in a console application or a service.

**Events**

OnChange(Sender; aChanges), OnSelectionChange and OnDecodeImage, see Events.

### Threading

A document is changed only in the thread that owns it, the main thread when it is shown in a view.

### Example

```pascal
uses
  Classes, SysUtils,
  sgcDiagram_Types, sgcDiagram_Model;

procedure ImportGrid(aDocument: TsgcDiagramDocument; aCount: Integer);
var
  i: Integer;
begin
  // a bulk load: no undo history, one repaint
  aDocument.BeginUndoSuspend;
  aDocument.BeginUpdate;
  try
    for i := 0 to aCount - 1 do
      aDocument.AddNode(dgsRectangle, (i mod 10) * 160, (i div 10) * 100,
        120, 60, 'Item ' + IntToStr(i + 1));
  finally
    aDocument.EndUpdate;
    aDocument.EndUndoSuspend;
  end;
end;

function CountIncoming(aDocument: TsgcDiagramDocument;
  const aId: string): Integer;
var
  oNode: TsgcDiagramNode;
  oList: TList;
  i: Integer;
begin
  Result := 0;
  oNode := aDocument.FindNode(aId);
  if oNode = nil then
    Exit;
  oList := TList.Create;
  try
    aDocument.ConnectorsOf(oNode, oList);
    for i := 0 to oList.Count - 1 do
      if TsgcDiagramConnector(oList[i]).TargetNodeId = oNode.Id then
        Inc(Result);
  finally
    oList.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Nodes: TsgcDiagramNodes (read-only)` | [TsgcDiagramNodes](./TsgcDiagramNodes.md) | The items, in z order (the last one on top). |
| `Connectors: TsgcDiagramConnectors (read-only)` | [TsgcDiagramConnectors](./TsgcDiagramConnectors.md) | The items, in z order (the last one on top). |
| `Layers: TsgcDiagramLayers (read-only)` | [TsgcDiagramLayers](./TsgcDiagramLayers.md) | The layers and the images shown by image nodes, by key (Images.Add, AddPNG, Find, Delete). |
| `Guides: TsgcDiagramDocumentGuides (read-only)` | [TsgcDiagramDocumentGuides](./TsgcDiagramDocumentGuides.md) |  |
| `Images: TsgcDiagramImages (read-only)` | [TsgcDiagramImages](./TsgcDiagramImages.md) | The layers and the images shown by image nodes, by key (Images.Add, AddPNG, Find, Delete). |
| `Selection: TsgcDiagramSelection (read-only)` | [TsgcDiagramSelection](./TsgcDiagramSelection.md) | The selected items: Add, Remove, Toggle, Clear, SelectAll, Contains, Count and Items. |
| `SpatialIndex: TsgcDiagramSpatialIndex (read-only)` | [TsgcDiagramSpatialIndex](./TsgcDiagramSpatialIndex.md) |  |
| `RouterCache: TsgcDiagramRouterCache` | [TsgcDiagramRouterCache](./TsgcDiagramRouterCache.md) |  |
| `FailedRoutes: TList (read-only)` | `TList` |  |
| `RouteDefer: Boolean` | `Boolean` |  |
| `RoutePending: Boolean (read-only)` | `Boolean` |  |
| `UndoStack: TObject (read-only)` | `TObject` |  |
| `Ids: TsgcDiagramIdGenerator (read-only)` | [TsgcDiagramIdGenerator](./TsgcDiagramIdGenerator.md) |  |
| `Loading: Boolean (read-only)` | `Boolean` | Read only state flags. |
| `InTransaction: Boolean (read-only)` | `Boolean` | Read only state flags. |
| `RouteDirtyCount: Integer (read-only)` | `Integer` |  |
| `RouteDirtyItems[aIndex: Integer]: TsgcDiagramItem (read-only)` | [TsgcDiagramItem](./TsgcDiagramItem.md) |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `GridSize: Integer` | `Integer` | The grid step in world units, 10 by default. |
| `NodeStyle: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) | The styles used where an item leaves a value at 0. |
| `ConnectorStyle: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) | The styles used where an item leaves a value at 0. |
| `DefaultConnectorKind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](./TsgcDiagramConnectorKind.md) | The kind of new connectors, dgcOrthogonal by default. |
| `Routing: TsgcDiagramRouting` | [TsgcDiagramRouting](./TsgcDiagramRouting.md) | The router settings: Margin (12), BendPenalty (40), Spacing (6) and AutoRoute (True). |
| `UndoLimit: Integer` | `Integer` | The number of undo steps kept, 100 by default. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcDiagramChangeEvent` | [TsgcDiagramChangeEvent](./TsgcDiagramChangeEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnDecodeImage: TsgcDiagramDecodeImageEvent` | [TsgcDiagramDecodeImageEvent](./TsgcDiagramDecodeImageEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function AddNode(aShape: TsgcDiagramShape; const aX, aY, aWidth, aHeight: Double; const aText: string = ''): TsgcDiagramNode;
function AddConnector(aSource, aTarget: TsgcDiagramNode; const aSourcePort: string = ''; const aTargetPort: string = ''): TsgcDiagramConnector;
function FindNode(const aId: string): TsgcDiagramNode;
function FindConnector(const aId: string): TsgcDiagramConnector;
procedure AddChangeListener(const aListener: TsgcDiagramChangeEvent);
procedure RemoveChangeListener(const aListener: TsgcDiagramChangeEvent);
procedure ConnectorsOf(aNode: TsgcDiagramNode; aList: TList);
procedure ChildrenOf(aContainer: TsgcDiagramNode; aList: TList);
procedure DeleteSelection;
function PoolOf(aLane: TsgcDiagramNode): TsgcDiagramNode;
procedure LanesOf(aPool: TsgcDiagramNode; aList: TList);
procedure RestackLanes(aPool: TsgcDiagramNode; aLanes: TList; aResized: TsgcDiagramNode = nil);
procedure RestackPool(aPool: TsgcDiagramNode; aResized: TsgcDiagramNode = nil);
procedure Clear;
procedure BeginUpdate;
procedure EndUpdate;
procedure BeginTransaction(const aCaption: string = '');
procedure EndTransaction;
procedure Rollback;
procedure BeginUndoSuspend;
procedure EndUndoSuspend;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
function UndoCaption: string;
function RedoCaption: string;
function Group: string;
procedure Ungroup;
procedure BringToFront;
procedure SendToBack;
function ContentBounds: TsgcDiagramRect;
procedure ItemsInRect(const aRect: TsgcDiagramRect; aList: TList; aFullyInside: Boolean = False);
procedure RouteAll;
procedure ClearRouteDirty;
procedure FlushRoutes;
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
function CopySelection: string;
procedure Paste(const aJSON: string = '');
function ResolveNodeStyle(aNode: TsgcDiagramNode): TsgcDiagramResolvedStyle;
function ResolveConnectorStyle(aConnector: TsgcDiagramConnector): TsgcDiagramResolvedStyle;
function LayerVisible(const aName: string): Boolean;
function LayerLocked(const aName: string): Boolean;
```

| Methods | Description |
| --- | --- |
| `AddNode` | Adds a node and returns it. |
| `AddConnector` | Adds a connector between two nodes; an empty port glues the end to the outline. |
| `FindNode` | Find an item by Id, nil when not found. |
| `FindConnector` | Find an item by Id, nil when not found. |
| `AddChangeListener` | Handlers called after OnChange with the same change set, for components that observe a document they do not own, such as TsgcDiagramDataBinding. When the outermost transaction ends or rolls back outside BeginUpdate they are called with an empty change set. In Delphi, when the document is destroyed every listener is called once more with Sender nil and an empty change set, then removed. Every edition. |
| `RemoveChangeListener` | Handlers called after OnChange with the same change set, for components that observe a document they do not own, such as TsgcDiagramDataBinding. When the outermost transaction ends or rolls back outside BeginUpdate they are called with an empty change set. In Delphi, when the document is destroyed every listener is called once more with Sender nil and an empty change set, then removed. Every edition. |
| `ConnectorsOf` | Fill a TList with the connectors of a node, or the children of a container. |
| `ChildrenOf` | Fill a TList with the connectors of a node, or the children of a container. |
| `DeleteSelection` | Delete the selected items, or everything. |
| `Clear` | Delete the selected items, or everything. |
| `BeginUpdate` | One repaint and one change notification for many changes. |
| `EndUpdate` | One repaint and one change notification for many changes. |
| `BeginTransaction` | Many changes as one undo step, or none of them. |
| `EndTransaction` | Many changes as one undo step, or none of them. |
| `Rollback` | Many changes as one undo step, or none of them. |
| `BeginUndoSuspend` | Changes in between are not recorded and clear both undo stacks; for bulk loads. |
| `EndUndoSuspend` | Changes in between are not recorded and clear both undo stacks; for bulk loads. |
| `Undo` | The undo history. |
| `Redo` | The undo history. |
| `CanUndo` | The undo history. |
| `CanRedo` | The undo history. |
| `UndoCaption` | The undo history. |
| `RedoCaption` | The undo history. |
| `Group` | Work on the selection. Group returns the new group Id. |
| `Ungroup` | Work on the selection. Group returns the new group Id. |
| `BringToFront` | Work on the selection. Group returns the new group Id. |
| `SendToBack` | Work on the selection. Group returns the new group Id. |
| `ContentBounds` | The bounds of every visible item. |
| `ItemsInRect` | Fills a TList with the items that meet, or lie inside, a rectangle. |
| `RouteAll` | Routes every connector again. |
| `SaveToJSON` | The JSON format. |
| `LoadFromJSON` | The JSON format. |
| `SaveToFile` | The JSON format. |
| `LoadFromFile` | The JSON format. |
| `SaveToStream` | The JSON format. |
| `LoadFromStream` | The JSON format. |
| `CopySelection` | A fragment of the document as JSON, and its paste. |
| `Paste` | A fragment of the document as JSON, and its paste. |
| `ResolveNodeStyle` | The style an item is drawn with, theme colours resolved. |
| `ResolveConnectorStyle` | The style an item is drawn with, theme colours resolved. |
| `LayerVisible` | How a layer is treated. |
| `LayerLocked` | How a layer is treated. |

## Method details

### AddNode

Adds a node and returns it.

```pascal
function AddNode(aShape: TsgcDiagramShape; const aX, aY, aWidth, aHeight: Double; const aText: string = ''): TsgcDiagramNode;
```

```cpp
TsgcDiagramNode * __fastcall AddNode(TsgcDiagramShape aShape, const double aX, const double aY, const double aWidth, const double aHeight, const UnicodeString aText = '');
```

### AddConnector

Adds a connector between two nodes; an empty port glues the end to the outline.

```pascal
function AddConnector(aSource, aTarget: TsgcDiagramNode; const aSourcePort: string = ''; const aTargetPort: string = ''): TsgcDiagramConnector;
```

```cpp
TsgcDiagramConnector * __fastcall AddConnector(TsgcDiagramNode * aSource, TsgcDiagramNode * aTarget, const UnicodeString aSourcePort = '', const UnicodeString aTargetPort = '');
```

### FindNode

Find an item by Id, nil when not found.

```pascal
function FindNode(const aId: string): TsgcDiagramNode;
```

```cpp
TsgcDiagramNode * __fastcall FindNode(const UnicodeString aId);
```

### FindConnector

Find an item by Id, nil when not found.

```pascal
function FindConnector(const aId: string): TsgcDiagramConnector;
```

```cpp
TsgcDiagramConnector * __fastcall FindConnector(const UnicodeString aId);
```

### AddChangeListener

Handlers called after OnChange with the same change set, for components that observe a document they do not own, such as TsgcDiagramDataBinding. When the outermost transaction ends or rolls back outside BeginUpdate they are called with an empty change set. In Delphi, when the document is destroyed every listener is called once more with Sender nil and an empty change set, then removed. Every edition.

```pascal
procedure AddChangeListener(const aListener: TsgcDiagramChangeEvent);
```

```cpp
void __fastcall AddChangeListener(const TsgcDiagramChangeEvent aListener);
```

### RemoveChangeListener

Handlers called after OnChange with the same change set, for components that observe a document they do not own, such as TsgcDiagramDataBinding. When the outermost transaction ends or rolls back outside BeginUpdate they are called with an empty change set. In Delphi, when the document is destroyed every listener is called once more with Sender nil and an empty change set, then removed. Every edition.

```pascal
procedure RemoveChangeListener(const aListener: TsgcDiagramChangeEvent);
```

```cpp
void __fastcall RemoveChangeListener(const TsgcDiagramChangeEvent aListener);
```

### ConnectorsOf

Fill a TList with the connectors of a node, or the children of a container.

```pascal
procedure ConnectorsOf(aNode: TsgcDiagramNode; aList: TList);
```

```cpp
void __fastcall ConnectorsOf(TsgcDiagramNode * aNode, TList * aList);
```

### ChildrenOf

Fill a TList with the connectors of a node, or the children of a container.

```pascal
procedure ChildrenOf(aContainer: TsgcDiagramNode; aList: TList);
```

```cpp
void __fastcall ChildrenOf(TsgcDiagramNode * aContainer, TList * aList);
```

### DeleteSelection

Delete the selected items, or everything.

```pascal
procedure DeleteSelection;
```

```cpp
void __fastcall DeleteSelection();
```

### Clear

Delete the selected items, or everything.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### BeginUpdate

One repaint and one change notification for many changes.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

One repaint and one change notification for many changes.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### BeginTransaction

Many changes as one undo step, or none of them.

```pascal
procedure BeginTransaction(const aCaption: string = '');
```

```cpp
void __fastcall BeginTransaction(const UnicodeString aCaption = '');
```

### EndTransaction

Many changes as one undo step, or none of them.

```pascal
procedure EndTransaction;
```

```cpp
void __fastcall EndTransaction();
```

### Rollback

Many changes as one undo step, or none of them.

```pascal
procedure Rollback;
```

```cpp
void __fastcall Rollback();
```

### BeginUndoSuspend

Changes in between are not recorded and clear both undo stacks; for bulk loads.

```pascal
procedure BeginUndoSuspend;
```

```cpp
void __fastcall BeginUndoSuspend();
```

### EndUndoSuspend

Changes in between are not recorded and clear both undo stacks; for bulk loads.

```pascal
procedure EndUndoSuspend;
```

```cpp
void __fastcall EndUndoSuspend();
```

### Undo

The undo history.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

The undo history.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CanUndo

The undo history.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

### CanRedo

The undo history.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

### UndoCaption

The undo history.

```pascal
function UndoCaption: string;
```

```cpp
UnicodeString __fastcall UndoCaption();
```

### RedoCaption

The undo history.

```pascal
function RedoCaption: string;
```

```cpp
UnicodeString __fastcall RedoCaption();
```

### Group

Work on the selection. Group returns the new group Id.

```pascal
function Group: string;
```

```cpp
UnicodeString __fastcall Group();
```

### Ungroup

Work on the selection. Group returns the new group Id.

```pascal
procedure Ungroup;
```

```cpp
void __fastcall Ungroup();
```

### BringToFront

Work on the selection. Group returns the new group Id.

```pascal
procedure BringToFront;
```

```cpp
void __fastcall BringToFront();
```

### SendToBack

Work on the selection. Group returns the new group Id.

```pascal
procedure SendToBack;
```

```cpp
void __fastcall SendToBack();
```

### ContentBounds

The bounds of every visible item.

```pascal
function ContentBounds: TsgcDiagramRect;
```

```cpp
TsgcDiagramRect __fastcall ContentBounds();
```

### ItemsInRect

Fills a TList with the items that meet, or lie inside, a rectangle.

```pascal
procedure ItemsInRect(const aRect: TsgcDiagramRect; aList: TList; aFullyInside: Boolean = False);
```

```cpp
void __fastcall ItemsInRect(const TsgcDiagramRect &aRect, TList * aList, bool aFullyInside = False);
```

### RouteAll

Routes every connector again.

```pascal
procedure RouteAll;
```

```cpp
void __fastcall RouteAll();
```

### SaveToJSON

The JSON format.

```pascal
function SaveToJSON: string;
```

```cpp
UnicodeString __fastcall SaveToJSON();
```

### LoadFromJSON

The JSON format.

```pascal
procedure LoadFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadFromJSON(const UnicodeString aJSON);
```

### SaveToFile

The JSON format.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### LoadFromFile

The JSON format.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### SaveToStream

The JSON format.

```pascal
procedure SaveToStream(aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * aStream);
```

### LoadFromStream

The JSON format.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### CopySelection

A fragment of the document as JSON, and its paste.

```pascal
function CopySelection: string;
```

```cpp
UnicodeString __fastcall CopySelection();
```

### Paste

A fragment of the document as JSON, and its paste.

```pascal
procedure Paste(const aJSON: string = '');
```

```cpp
void __fastcall Paste(const UnicodeString aJSON = '');
```

### ResolveNodeStyle

The style an item is drawn with, theme colours resolved.

```pascal
function ResolveNodeStyle(aNode: TsgcDiagramNode): TsgcDiagramResolvedStyle;
```

```cpp
TsgcDiagramResolvedStyle __fastcall ResolveNodeStyle(TsgcDiagramNode * aNode);
```

### ResolveConnectorStyle

The style an item is drawn with, theme colours resolved.

```pascal
function ResolveConnectorStyle(aConnector: TsgcDiagramConnector): TsgcDiagramResolvedStyle;
```

```cpp
TsgcDiagramResolvedStyle __fastcall ResolveConnectorStyle(TsgcDiagramConnector * aConnector);
```

### LayerVisible

How a layer is treated.

```pascal
function LayerVisible(const aName: string): Boolean;
```

```cpp
bool __fastcall LayerVisible(const UnicodeString aName);
```

### LayerLocked

How a layer is treated.

```pascal
function LayerLocked(const aName: string): Boolean;
```

```cpp
bool __fastcall LayerLocked(const UnicodeString aName);
```

