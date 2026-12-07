# TsgcDiagramDataBinding

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram
host: none (model, shared by every host)
delphi: TsgcDiagramDataBinding (unit sgcDiagram_Data)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcDiagramDataBinding (unit sgcDiagram_Data) builds a diagram from rows, typically an org chart or a flowchart: every row becomes a node, and every parent key, or every row of a links dataset, a connector. It follows the changes of the rows and, with WriteBack, writes the changes of the diagram back. It is framework neutral and works with the VCL view, the FMX view or a document alone. Field and column names are not case sensitive.

### Rules

- A row with an empty key, or a key an earlier row used, gives no node. An empty, unknown or repeated parent key, or the row's own key, gives no connector, so a row whose parents are all unknown is a root.
- A rebuild (Refresh, or Active set to True) clears the document (items, layers and images), creates the items, applies the layout and routes the connectors in one BeginUpdate, so the view repaints once. It is not an undo step and it clears both undo stacks.
- A live update synchronises by Id: removed rows delete their items, new rows add items, and an existing node keeps its position, size and text unless its row changed that value. The selection survives. A live update is not an undo step, and when it changes the diagram it clears both undo stacks.
- With WriteBack False (default) the binding never writes to the data. With WriteBack True the changes of the diagram are written into the datasets; Table is never written.
- No rebuild runs at design time, so the views never store a generated diagram in the form file.
- See Data Binding for live updates and a full example, and Two Way Data Binding for positions, links, layout and write back.

### Community edition

TsgcDiagramDataBinding needs SGC_DIAGRAM_ADVANCED: in the Community edition the unit sgcDiagram_Data is empty and the component is not registered.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcDiagramConnectorKind ConnectorKind { get; set; }` | [TsgcDiagramConnectorKind](../types/TsgcDiagramConnectorKind.md) |
| `DataRow CurrentRow { get; }` | `DataRow` |
| `DataTable DataSource { get; set; }` | `DataTable` |
| `TsgcDiagramDirection Direction { get; set; }` | [TsgcDiagramDirection](../types/TsgcDiagramDirection.md) |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `string HeightField { get; set; }` | `string` |
| `string KeyField { get; set; }` | `string` |
| `string LabelField { get; set; }` | `string` |
| `TsgcDiagramBindingLayout Layout { get; set; }` | [TsgcDiagramBindingLayout](../types/TsgcDiagramBindingLayout.md) |
| `DataTable LinkDataSource { get; set; }` | `DataTable` |
| `string LinkFromField { get; set; }` | `string` |
| `string LinkKeyField { get; set; }` | `string` |
| `string LinkLabelField { get; set; }` | `string` |
| `string LinkToField { get; set; }` | `string` |
| `IsgcUITable LinksTable { get; set; }` | [IsgcUITable](../types/IsgcUITable.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `int NodeHeight { get; set; }` | `int` |
| `TsgcDiagramShape NodeShape { get; set; }` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) |
| `int NodeWidth { get; set; }` | `int` |
| `TsgcDiagramDataBeforeWriteBackEvent OnBeforeWriteBack { get; set; }` | [TsgcDiagramDataBeforeWriteBackEvent](../types/TsgcDiagramDataBeforeWriteBackEvent.md) |
| `TsgcDiagramDataConnectorEvent OnCreateConnector { get; set; }` | [TsgcDiagramDataConnectorEvent](../types/TsgcDiagramDataConnectorEvent.md) |
| `TsgcDiagramDataNodeEvent OnCreateNode { get; set; }` | [TsgcDiagramDataNodeEvent](../types/TsgcDiagramDataNodeEvent.md) |
| `TsgcDiagramDataWriteBackEvent OnWriteBack { get; set; }` | [TsgcDiagramDataWriteBackEvent](../types/TsgcDiagramDataWriteBackEvent.md) |
| `TsgcDiagramDataWriteBackErrorEvent OnWriteBackError { get; set; }` | [TsgcDiagramDataWriteBackErrorEvent](../types/TsgcDiagramDataWriteBackErrorEvent.md) |
| `string ParentField { get; set; }` | `string` |
| `string ParentSeparator { get; set; }` | `string` |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](../types/IsgcUITable.md) |
| `object Target { get; set; }` | `object` |
| `int Throttle { get; set; }` | `int` |
| `TsgcDiagramTreeStyle TreeStyle { get; set; }` | [TsgcDiagramTreeStyle](../types/TsgcDiagramTreeStyle.md) |
| `string WidthField { get; set; }` | `string` |
| `bool WriteBack { get; set; }` | `bool` |
| `string XField { get; set; }` | `string` |
| `string YField { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyLayout()` | `void` |
| `void CheckQueued()` | `void` |
| `void Dispose()` | `void` |
| `void Refresh()` | `void` |

