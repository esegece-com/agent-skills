# TsgcDiagramDocument

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Nodes: TsgcDiagramNodes (read-only)` | [TsgcDiagramNodes](./TsgcDiagramNodes.md) |
| `Connectors: TsgcDiagramConnectors (read-only)` | [TsgcDiagramConnectors](./TsgcDiagramConnectors.md) |
| `Layers: TsgcDiagramLayers (read-only)` | [TsgcDiagramLayers](./TsgcDiagramLayers.md) |
| `Guides: TsgcDiagramDocumentGuides (read-only)` | [TsgcDiagramDocumentGuides](./TsgcDiagramDocumentGuides.md) |
| `Images: TsgcDiagramImages (read-only)` | [TsgcDiagramImages](./TsgcDiagramImages.md) |
| `Selection: TsgcDiagramSelection (read-only)` | [TsgcDiagramSelection](./TsgcDiagramSelection.md) |
| `SpatialIndex: TsgcDiagramSpatialIndex (read-only)` | [TsgcDiagramSpatialIndex](./TsgcDiagramSpatialIndex.md) |
| `RouterCache: TsgcDiagramRouterCache` | [TsgcDiagramRouterCache](./TsgcDiagramRouterCache.md) |
| `FailedRoutes: TList (read-only)` | `TList` |
| `RouteDefer: Boolean` | `Boolean` |
| `RoutePending: Boolean (read-only)` | `Boolean` |
| `UndoStack: TObject (read-only)` | `TObject` |
| `Ids: TsgcDiagramIdGenerator (read-only)` | [TsgcDiagramIdGenerator](./TsgcDiagramIdGenerator.md) |
| `Loading: Boolean (read-only)` | `Boolean` |
| `InTransaction: Boolean (read-only)` | `Boolean` |
| `RouteDirtyCount: Integer (read-only)` | `Integer` |
| `RouteDirtyItems[aIndex: Integer]: TsgcDiagramItem (read-only)` | [TsgcDiagramItem](./TsgcDiagramItem.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `GridSize: Integer` | `Integer` |
| `NodeStyle: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) |
| `ConnectorStyle: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) |
| `DefaultConnectorKind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](./TsgcDiagramConnectorKind.md) |
| `Routing: TsgcDiagramRouting` | [TsgcDiagramRouting](./TsgcDiagramRouting.md) |
| `UndoLimit: Integer` | `Integer` |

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

