# TsgcDiagramPort

kind: class
unit: sgcDiagram_Model

## Overview

A port is a named point on a node where connector ends are glued. A node with an empty Ports collection uses the default ports of its shape: the midpoints of the sides, named left, top, right and bottom.

### Example

```pascal
uses
  sgcDiagram_Types, sgcDiagram_Model;

procedure AddTypedPorts(aNode: TsgcDiagramNode);
begin
  with aNode.Ports.Add do
  begin
    Id := 'in';
    X := 0;
    Y := 0.5;
    Side := dgpLeft;
    Flow := dgfIn;
    Caption := 'Input';
  end;
  with aNode.Ports.Add do
  begin
    Id := 'out';
    X := 1;
    Y := 0.5;
    Side := dgpRight;
    Flow := dgfOut;
    Caption := 'Output';
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Id: string` | `string` | The name used by SourcePortId and TargetPortId. |
| `X: Double` | `Double` | The position as a fraction of the node box, 0 to 1 (0.5 by default). |
| `Y: Double` | `Double` | The position as a fraction of the node box, 0 to 1 (0.5 by default). |
| `Side: TsgcDiagramPortSide` | [TsgcDiagramPortSide](./TsgcDiagramPortSide.md) | The side a connector leaves from: dgpAuto (default), dgpLeft, dgpTop, dgpRight or dgpBottom. |
| `Flow: TsgcDiagramPortFlow` | [TsgcDiagramPortFlow](./TsgcDiagramPortFlow.md) | dgfBoth (default), dgfIn or dgfOut: which ends may glue to the port. |
| `Caption: string` | `string` | A text drawn next to the port. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

