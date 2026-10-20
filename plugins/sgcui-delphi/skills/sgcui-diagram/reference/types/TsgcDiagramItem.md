# TsgcDiagramItem

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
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
procedure BeforeDestruction;
function ItemBounds: TsgcDiagramRect;
function IsVisible: Boolean;
function IsLocked: Boolean;
```

