# TsgcDiagramDataBinding

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram
host: none (model, shared by every host)
delphi: TsgcDiagramDataBinding (unit sgcDiagram_Data)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcDiagramConnectorKind ConnectorKind { get; set; }` | [TsgcDiagramConnectorKind](../types/TsgcDiagramConnectorKind.md) |
| `DataRow CurrentRow { get; }` | `DataRow` |
| `DataTable DataSource { get; set; }` | `DataTable` |
| `TsgcDiagramDirection Direction { get; set; }` | [TsgcDiagramDirection](../types/TsgcDiagramDirection.md) |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `string KeyField { get; set; }` | `string` |
| `string LabelField { get; set; }` | `string` |
| `TsgcDiagramBindingLayout Layout { get; set; }` | [TsgcDiagramBindingLayout](../types/TsgcDiagramBindingLayout.md) |
| `string LinkFromField { get; set; }` | `string` |
| `string LinkLabelField { get; set; }` | `string` |
| `string LinkToField { get; set; }` | `string` |
| `IsgcUITable LinksTable { get; set; }` | [IsgcUITable](../types/IsgcUITable.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `int NodeHeight { get; set; }` | `int` |
| `TsgcDiagramShape NodeShape { get; set; }` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) |
| `int NodeWidth { get; set; }` | `int` |
| `TsgcDiagramDataConnectorEvent OnCreateConnector { get; set; }` | [TsgcDiagramDataConnectorEvent](../types/TsgcDiagramDataConnectorEvent.md) |
| `TsgcDiagramDataNodeEvent OnCreateNode { get; set; }` | [TsgcDiagramDataNodeEvent](../types/TsgcDiagramDataNodeEvent.md) |
| `string ParentField { get; set; }` | `string` |
| `string ParentSeparator { get; set; }` | `string` |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](../types/IsgcUITable.md) |
| `object Target { get; set; }` | `object` |
| `TsgcDiagramTreeStyle TreeStyle { get; set; }` | [TsgcDiagramTreeStyle](../types/TsgcDiagramTreeStyle.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CheckQueued()` | `void` |
| `void Dispose()` | `void` |
| `void Refresh()` | `void` |

