# TsgcDiagramNode

kind: class
unit: sgcDiagram_Model

## Overview

A node is a shape with a text: a process step, a decision, a person of an org chart or a container of other nodes. Nodes are created with Document.AddNode and live in Document.Nodes.

### Example

```pascal
uses
  SysUtils,
  sgcUICore_Canvas, sgcDiagram_Types, sgcDiagram_Model;

function AddOrderNode(aDocument: TsgcDiagramDocument;
  aOrderNo: Integer): TsgcDiagramNode;
begin
  Result := aDocument.AddNode(dgsDocument, 40, 40, 160, 80, 'Order');
  Result.TextAlign := thaLeft;
  Result.Tag := aOrderNo;
  Result.Data := '{"order":' + IntToStr(aOrderNo) + '}';
  Result.Angle := -5;
end;

procedure PutInContainer(aContainer, aNode: TsgcDiagramNode);
begin
  aNode.ContainerId := aContainer.Id;
  aNode.SetBounds(aContainer.Left + 20, aContainer.Top + 40, aNode.Width,
    aNode.Height);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `BoundsRect: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) | The box and its centre. |
| `Center: TsgcDiagramPoint (read-only)` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) | The box and its centre. |
| `Shape: TsgcDiagramShape` | [TsgcDiagramShape](./TsgcDiagramShape.md) | The shape, dgsRectangle by default. |
| `Left: Double` | `Double` | The box in world units (120 by 60 by default). |
| `Top: Double` | `Double` | The box in world units (120 by 60 by default). |
| `Width: Double` | `Double` | The box in world units (120 by 60 by default). |
| `Height: Double` | `Double` | The box in world units (120 by 60 by default). |
| `Angle: Double` | `Double` | The rotation in degrees, clockwise, around the centre. |
| `Text: string` | `string` | The text and its alignment (centred by default). |
| `TextAlign: TsgcUITextHAlign` | [TsgcUITextHAlign](./TsgcUITextHAlign.md) | The text and its alignment (centred by default). |
| `TextVAlign: TsgcUITextVAlign` | [TsgcUITextVAlign](./TsgcUITextVAlign.md) | The text and its alignment (centred by default). |
| `Ports: TsgcDiagramPorts` | [TsgcDiagramPorts](./TsgcDiagramPorts.md) | The ports; empty uses the default ports of the shape. |
| `ContainerId: string` | `string` | The Id of the container node that holds this node. |
| `GroupId: string` | `string` | The group of the node; the nodes of a group are selected and moved together. |
| `ImageKey: string` | `string` | The key in Document.Images of the image drawn by a dgsImage node. |
| `PathData: string` | `string` | The outline of a dgsPath node, in SVG path syntax in a 0..100 box. |
| `StencilId: string` | `string` |  |
| `Props: TStrings` | `TStrings` |  |
| `Visible: Boolean` | `Boolean` | False hides the node. |
| `ContainerKind: TsgcDiagramContainerKind` | [TsgcDiagramContainerKind](./TsgcDiagramContainerKind.md) |  |
| `Orientation: TsgcDiagramContainerOrientation` | [TsgcDiagramContainerOrientation](./TsgcDiagramContainerOrientation.md) |  |
| `HeaderSize: Double` | `Double` |  |
| `ClipChildren: Boolean` | `Boolean` |  |
| `Collapsed: Boolean` | `Boolean` |  |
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
procedure SetBounds(const aLeft, aTop, aWidth, aHeight: Double);
procedure MoveBy(const aDX, aDY: Double);
function ItemBounds: TsgcDiagramRect;
function IsVisible: Boolean;
function PortPoint(const aPortId: string): TsgcDiagramPoint;
procedure BeforeDestruction;
function IsLocked: Boolean;
```

| Methods | Description |
| --- | --- |
| `SetBounds` | Move or resize the node in one change. |
| `MoveBy` | Move or resize the node in one change. |
| `PortPoint` | The world position of a port. |

## Method details

### SetBounds

Move or resize the node in one change.

```pascal
procedure SetBounds(const aLeft, aTop, aWidth, aHeight: Double);
```

```cpp
void __fastcall SetBounds(const double aLeft, const double aTop, const double aWidth, const double aHeight);
```

### MoveBy

Move or resize the node in one change.

```pascal
procedure MoveBy(const aDX, aDY: Double);
```

```cpp
void __fastcall MoveBy(const double aDX, const double aDY);
```

### PortPoint

The world position of a port.

```pascal
function PortPoint(const aPortId: string): TsgcDiagramPoint;
```

```cpp
TsgcDiagramPoint __fastcall PortPoint(const UnicodeString aPortId);
```

