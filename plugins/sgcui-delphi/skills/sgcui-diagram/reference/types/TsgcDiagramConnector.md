# TsgcDiagramConnector

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
| `SourcePoint: TsgcDiagramPoint` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) |
| `TargetPoint: TsgcDiagramPoint` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) |
| `Waypoints: TsgcDiagramPointArray` | `TsgcDiagramPointArray` |
| `Points: TsgcDiagramPointArray (read-only)` | `TsgcDiagramPointArray` |
| `RouteFailed: Boolean (read-only)` | `Boolean` |
| `RouteStale: Boolean` | `Boolean` |
| `Kind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](./TsgcDiagramConnectorKind.md) |
| `SourceNodeId: string` | `string` |
| `SourcePortId: string` | `string` |
| `TargetNodeId: string` | `string` |
| `TargetPortId: string` | `string` |
| `StartArrow: TsgcDiagramArrow` | [TsgcDiagramArrow](./TsgcDiagramArrow.md) |
| `EndArrow: TsgcDiagramArrow` | [TsgcDiagramArrow](./TsgcDiagramArrow.md) |
| `ArrowSize: Double` | `Double` |
| `Labels: TsgcDiagramLabels` | [TsgcDiagramLabels](./TsgcDiagramLabels.md) |
| `LineStyle: string` | `string` |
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
function ItemBounds: TsgcDiagramRect;
function IsVisible: Boolean;
procedure SetRoute(const aPoints: TsgcDiagramPointArray; aFailed: Boolean = False);
procedure BeforeDestruction;
function IsLocked: Boolean;
```

