# TsgcDiagramMindMap

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `string CentralStencilId { get; set; }` | `string` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `TsgcDiagramMindMapLayout Layout { get; }` | [TsgcDiagramMindMapLayout](TsgcDiagramMindMapLayout.md) |
| `string MainStencilId { get; set; }` | `string` |
| `bool MindMapMode { get; set; }` | `bool` |
| `string SubStencilId { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnEditTopic` | [TsgcDiagramMindMapTopicEvent](TsgcDiagramMindMapTopicEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDiagramNode AddCentralTopic(double aX, double aY, string aText)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramNode AddChildTopic(TsgcDiagramNode aParent, string aText)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramNode AddSiblingTopic(TsgcDiagramNode aNode, string aText)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void ChildTopics(TsgcDiagramNode aNode, List<TsgcDiagramNode> aList)` | `void` |
| `void Collapse(TsgcDiagramNode aNode)` | `void` |
| `void DeleteTopic(TsgcDiagramNode aNode)` | `void` |
| `int DepthOf(TsgcDiagramNode aNode)` | `int` |
| `void Expand(TsgcDiagramNode aNode)` | `void` |
| `bool HandleKey(TsgcDiagramMindMapKey aKey)` | `bool` |
| `bool IsCollapsed(TsgcDiagramNode aNode)` | `bool` |
| `TsgcDiagramNode ParentOf(TsgcDiagramNode aNode)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void Relayout(TsgcDiagramNode aNode)` | `void` |
| `TsgcDiagramNode RootOf(TsgcDiagramNode aNode)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramNode SelectedTopic()` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `string StencilIdOf(int aDepth)` | `string` |
| `void ToggleCollapse(TsgcDiagramNode aNode)` | `void` |

