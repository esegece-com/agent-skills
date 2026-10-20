# TsgcDiagramMindMap

kind: class
unit: sgcDiagram_MindMap

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcDiagramDocument (read-only)` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Layout: TsgcDiagramMindMapLayout (read-only)` | [TsgcDiagramMindMapLayout](./TsgcDiagramMindMapLayout.md) |
| `MindMapMode: Boolean` | `Boolean` |
| `CentralStencilId: string` | `string` |
| `MainStencilId: string` | `string` |
| `SubStencilId: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnEditTopic: TsgcDiagramMindMapTopicEvent` | [TsgcDiagramMindMapTopicEvent](./TsgcDiagramMindMapTopicEvent.md) |

## Methods

```pascal
function ParentOf(aNode: TsgcDiagramNode): TsgcDiagramNode;
function RootOf(aNode: TsgcDiagramNode): TsgcDiagramNode;
function DepthOf(aNode: TsgcDiagramNode): Integer;
function StencilIdOf(aDepth: Integer): string;
function SelectedTopic: TsgcDiagramNode;
function AddCentralTopic(const aX, aY: Double; const aText: string = '') : TsgcDiagramNode;
function AddChildTopic(aParent: TsgcDiagramNode; const aText: string = '') : TsgcDiagramNode;
function AddSiblingTopic(aNode: TsgcDiagramNode; const aText: string = '') : TsgcDiagramNode;
procedure DeleteTopic(aNode: TsgcDiagramNode);
procedure Relayout(aNode: TsgcDiagramNode);
procedure ChildTopics(aNode: TsgcDiagramNode; aList: TList);
function IsCollapsed(aNode: TsgcDiagramNode): Boolean;
procedure Collapse(aNode: TsgcDiagramNode);
procedure Expand(aNode: TsgcDiagramNode);
procedure ToggleCollapse(aNode: TsgcDiagramNode);
function HandleKey(aKey: TsgcDiagramMindMapKey): Boolean;
```

