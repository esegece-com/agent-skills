# TsgcDiagramNode

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
| `BoundsRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `Center: TsgcDiagramPoint (read-only)` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) |
| `Shape: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) |
| `Left: Double` | `Double` |
| `Top: Double` | `Double` |
| `Width: Double` | `Double` |
| `Height: Double` | `Double` |
| `Angle: Double` | `Double` |
| `Text: string` | `string` |
| `TextAlign: TsgcUITextHAlign` | [TsgcUITextHAlign](./TsgcUITextHAlign.md) |
| `TextVAlign: TsgcUITextVAlign` | [TsgcUITextVAlign](./TsgcUITextVAlign.md) |
| `Ports: TsgcDiagramPorts` | [TsgcDiagramPorts](./TsgcDiagramPorts.md) |
| `ContainerId: string` | `string` |
| `GroupId: string` | `string` |
| `ImageKey: string` | `string` |
| `PathData: string` | `string` |
| `StencilId: string` | `string` |
| `Props: TStrings` | `TStrings` |
| `Visible: Boolean` | `Boolean` |
| `ContainerKind: TsgcDiagramContainerKind` | [TsgcDiagramContainerKind](./TsgcDiagramContainerKind.md) |
| `Orientation: TsgcDiagramContainerOrientation` | [TsgcDiagramContainerOrientation](./TsgcDiagramContainerOrientation.md) |
| `HeaderSize: Double` | `Double` |
| `ClipChildren: Boolean` | `Boolean` |
| `Collapsed: Boolean` | `Boolean` |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Selected: Boolean` | `Boolean` |
| `RouteOldBounds: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `Slot: Integer (read-only)` | `Integer` |
| `Id: string` | `string` |
| `Style: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) |
| `Layer: string` | `string` |
| `Locked: Boolean` | `Boolean` |
| `Data: string` | `string` |
| `Tag: Integer` | `Integer` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetBounds(const aLeft, aTop, aWidth, aHeight: Double);
procedure MoveBy(const aDX, aDY: Double);
function ItemBounds: TsgcDiagramRect;
function IsVisible: Boolean;
function PortPoint(const aPortId: string): TsgcDiagramPoint;
procedure BeforeDestruction;
function IsLocked: Boolean;
```

