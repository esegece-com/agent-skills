# TsgcDiagramConnector

kind: class
unit: sgcDiagram_Model

## Overview

A connector joins two nodes, or a node and a free point. Its route is computed by the router from its Kind. Connectors are created with Document.AddConnector and live in Document.Connectors.

### Community edition

Without SGC_DIAGRAM_ADVANCED a dgcOrthogonal connector is routed as an elbow: no obstacle avoidance and no nudging, and RouteFailed stays False.

### Example

```pascal
uses
  sgcDiagram_Types, sgcDiagram_Model;

procedure ConnectWithLabel(aDocument: TsgcDiagramDocument;
  aFrom, aTo: TsgcDiagramNode; const aText: string);
var
  oConnector: TsgcDiagramConnector;
begin
  oConnector := aDocument.AddConnector(aFrom, aTo);
  oConnector.Kind := dgcCurved;
  oConnector.StartArrow := dgaCircle;
  oConnector.EndArrow := dgaOpenTriangle;
  oConnector.Style.Dash := dgdDash;
  with oConnector.Labels.Add do
  begin
    Text := aText;
    Position := 0.25;
    Offset := -12;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `SourcePoint: TsgcDiagramPoint` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) | The free ends, used when the node Id is empty. |
| `TargetPoint: TsgcDiagramPoint` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) | The free ends, used when the node Id is empty. |
| `Waypoints: TsgcDiagramPointArray` | `TsgcDiagramPointArray` | The points a straight or curved connector passes through. |
| `Points: TsgcDiagramPointArray (read-only)` | `TsgcDiagramPointArray` | Public, read only. The current route. |
| `RouteFailed: Boolean (read-only)` | `Boolean` | Public, read only. True when the router found no path around the nodes. |
| `RouteStale: Boolean` | `Boolean` |  |
| `Kind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](./TsgcDiagramConnectorKind.md) | dgcStraight, dgcOrthogonal or dgcCurved. |
| `SourceNodeId: string` | `string` | The glued ends. An empty port glues the end to the outline of the node. |
| `SourcePortId: string` | `string` | The glued ends. An empty port glues the end to the outline of the node. |
| `TargetNodeId: string` | `string` | The glued ends. An empty port glues the end to the outline of the node. |
| `TargetPortId: string` | `string` | The glued ends. An empty port glues the end to the outline of the node. |
| `StartArrow: TsgcDiagramArrow` | [TsgcDiagramArrow](./TsgcDiagramArrow.md) | The arrow heads (dgaNone and dgaTriangle by default) and their size (10). |
| `EndArrow: TsgcDiagramArrow` | [TsgcDiagramArrow](./TsgcDiagramArrow.md) | The arrow heads (dgaNone and dgaTriangle by default) and their size (10). |
| `ArrowSize: Double` | `Double` | The arrow heads (dgaNone and dgaTriangle by default) and their size (10). |
| `Labels: TsgcDiagramLabels` | [TsgcDiagramLabels](./TsgcDiagramLabels.md) | The labels: Text, Position along the path from 0 to 1 (0.5 by default) and Offset from the path. |
| `LineStyle: string` | `string` |  |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) | Public, read only. |
| `Selected: Boolean` | `Boolean` | Public, read only. |
| `RouteOldBounds: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |  |
| `Slot: Integer (read-only)` | `Integer` |  |
| `Id: string` | `string` | The unique Id of the item in the document; AddNode and AddConnector generate one. |
| `Style: TsgcDiagramStyle` | [TsgcDiagramStyle](./TsgcDiagramStyle.md) | The style of the item; values at 0 come from the document style. |
| `Layer: string` | `string` | The name of the layer; empty for the default layer. |
| `Locked: Boolean` | `Boolean` | True keeps the item from being selected and edited. |
| `Data: string` | `string` | Application data: a string (saved in the file) and an integer. |
| `Tag: Integer` | `Integer` | Application data: a string (saved in the file) and an integer. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function ItemBounds: TsgcDiagramRect;
function IsVisible: Boolean;
procedure SetRoute(const aPoints: TsgcDiagramPointArray; aFailed: Boolean = False);
procedure BeforeDestruction;
function IsLocked: Boolean;
```

| Methods | Description |
| --- | --- |
| `SetRoute` | Sets the route; used by the router and by the layouts. |

## Method details

### SetRoute

Sets the route; used by the router and by the layouts.

```pascal
procedure SetRoute(const aPoints: TsgcDiagramPointArray; aFailed: Boolean = False);
```

```cpp
void __fastcall SetRoute(const TsgcDiagramPointArray aPoints, bool aFailed = False);
```

