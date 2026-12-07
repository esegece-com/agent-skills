# TsgcDiagramDataBinding

unit: sgcDiagram_Data

Add `sgcDiagram_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

### Example

```pascal
uses
  DB,
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_Data, sgcDiagram_VCL;

function BindStaff(aView: TsgcVCLDiagramView; aDataSource: TDataSource)
  : TsgcDiagramDataBinding;
begin
  Result := TsgcDiagramDataBinding.Create(aView.Owner);
  Result.KeyField := 'EmpNo';
  Result.ParentField := 'ManagerNo';
  Result.LabelField := 'FullName';
  Result.Layout := dgbTree;
  Result.TreeStyle := dgoCompactLeaves;
  Result.Target := aView;
  Result.DataSource := aDataSource;
  Result.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Document;` | Public. A document to fill directly; when assigned it is used instead of the document of Target. It is not owned: set it to nil before the document is freed. |
| `Table: IsgcUITable` | [IsgcUITable](../types/IsgcUITable.md) | `__property _di_IsgcUITable Table;` | Public. An IsgcUITable that gives the rows; when assigned it is read instead of DataSource. Set it to nil before the table object is freed. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | True builds the diagram and starts following the data. |
| `ConnectorKind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](../types/TsgcDiagramConnectorKind.md) | `__property TsgcDiagramConnectorKind ConnectorKind;` | The kind of the connectors, dgcOrthogonal by default. |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` | The TDataSource whose DataSet gives the rows. |
| `Direction: TsgcDiagramDirection` | [TsgcDiagramDirection](../types/TsgcDiagramDirection.md) | `__property TsgcDiagramDirection Direction;` | Passed to the layout: dglTopToBottom and dgoStandard by default. |
| `HeightField: string` | `string` | `__property UnicodeString HeightField;` | The fields with the width and the height of a node. A null value uses NodeWidth or NodeHeight. |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` | The field with the unique key of a row. The key becomes the node Id, so Document.FindNode(key) finds the node. |
| `LabelField: string` | `string` | `__property UnicodeString LabelField;` | The field shown as the node text; the key when empty. |
| `Layout: TsgcDiagramBindingLayout` | [TsgcDiagramBindingLayout](../types/TsgcDiagramBindingLayout.md) | `__property TsgcDiagramBindingLayout Layout;` | dgbAuto (default) applies the tree layout when no node has two parents, else the layered layout; dgbTree and dgbLayered force one; dgbNone keeps the nodes in rows, in row order. |
| `LinkDataSource: TDataSource` | `TDataSource` | `__property TDataSource * LinkDataSource;` | The TDataSource of the links: when its DataSet is open and LinkFromField and LinkToField are set, every row gives one connector, and ParentField gives none. |
| `LinkFromField: string` | `string` | `__property UnicodeString LinkFromField;` | The fields of a link row with the keys of the start node and of the end node. |
| `LinkKeyField: string` | `string` | `__property UnicodeString LinkKeyField;` | The field of a link row with the connector Id. Optional: without it a link row is located on its from and to keys. |
| `LinkToField: string` | `string` | `__property UnicodeString LinkToField;` | The fields of a link row with the keys of the start node and of the end node. |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` | True (default) updates the diagram after the data changes. The update synchronises by Id, it does not rebuild. |
| `NodeHeight: Integer` | `Integer` | `__property int NodeHeight;` | The shape and size of the nodes: dgsRoundRect, 140 by 60 by default. |
| `NodeShape: TsgcDiagramShape` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) | `__property TsgcDiagramShape NodeShape;` | The shape and size of the nodes: dgsRoundRect, 140 by 60 by default. |
| `NodeWidth: Integer` | `Integer` | `__property int NodeWidth;` | The shape and size of the nodes: dgsRoundRect, 140 by 60 by default. |
| `ParentField: string` | `string` | `__property UnicodeString ParentField;` | The field with the key of the parent, or several keys separated by ParentSeparator. |
| `ParentSeparator: string` | `string` | `__property UnicodeString ParentSeparator;` | The separator of several parent keys, a semicolon by default. Several parents make a flowchart instead of a tree. |
| `Target: TComponent` | `TComponent` | `__property TComponent * Target;` | The view that shows the diagram: any component that implements IsgcDiagramDocumentOwner, such as TsgcVCLDiagramView and TsgcFMXDiagramView. |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` | Milliseconds, 0 by default. A live update requested within Throttle ms of the last one waits for the end of that window, so a burst of changes gives one update per window. Delphi 2010 and later. |
| `TreeStyle: TsgcDiagramTreeStyle` | [TsgcDiagramTreeStyle](../types/TsgcDiagramTreeStyle.md) | `__property TsgcDiagramTreeStyle TreeStyle;` | Passed to the layout: dglTopToBottom and dgoStandard by default. |
| `WidthField: string` | `string` | `__property UnicodeString WidthField;` | The fields with the width and the height of a node. A null value uses NodeWidth or NodeHeight. |
| `WriteBack: Boolean` | `Boolean` | `__property bool WriteBack;` | False (default). True writes the changes of the diagram (moved, resized, renamed, added and deleted nodes, and the connectors of LinkDataSource) into the datasets. See Two Way Data Binding. |
| `XField: string` | `string` | `__property UnicodeString XField;` | The fields with the left and the top of a node. When both are set and a row has both values, the nodes keep these positions and the layout does not run on a rebuild. |
| `YField: string` | `string` | `__property UnicodeString YField;` | The fields with the left and the top of a node. When both are set and a row has both values, the nodes keep these positions and the layout does not run on a rebuild. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeWriteBack: TsgcDiagramDataBeforeWriteBackEvent` | [TsgcDiagramDataBeforeWriteBackEvent](../types/TsgcDiagramDataBeforeWriteBackEvent.md) | `__property TsgcDiagramDataBeforeWriteBackEvent OnBeforeWriteBack;` | Fires before a row is inserted, updated or deleted by the write back. aTable is ddtNodes or ddtLinks, aKind is dwkInsert, dwkUpdate or dwkDelete. Set aAllow to False to skip it: the diagram goes back to the data. |
| `OnCreateConnector: TsgcDiagramDataConnectorEvent` | [TsgcDiagramDataConnectorEvent](../types/TsgcDiagramDataConnectorEvent.md) | `__property TsgcDiagramDataConnectorEvent OnCreateConnector;` | Runs for every connector once every node exists. aRow is the row of the child node, or of the link row; the DataSet is not positioned on it. |
| `OnCreateNode: TsgcDiagramDataNodeEvent` | [TsgcDiagramDataNodeEvent](../types/TsgcDiagramDataNodeEvent.md) | `__property TsgcDiagramDataNodeEvent OnCreateNode;` | Runs for every node row on every load, for new and existing nodes, after the text, shape and size are set. aRow is the 0 based row, and the DataSet is positioned on it. |
| `OnWriteBack: TsgcDiagramDataWriteBackEvent` | [TsgcDiagramDataWriteBackEvent](../types/TsgcDiagramDataWriteBackEvent.md) | `__property TsgcDiagramDataWriteBackEvent OnWriteBack;` | Fires after a row was posted or deleted. |
| `OnWriteBackError: TsgcDiagramDataWriteBackErrorEvent` | [TsgcDiagramDataWriteBackErrorEvent](../types/TsgcDiagramDataWriteBackErrorEvent.md) | `__property TsgcDiagramDataWriteBackErrorEvent OnWriteBackError;` | A Post or Delete failed: the row is cancelled and the diagram goes back to the data. aHandled True (default) swallows the exception. |

## Methods

Delphi

```pascal
procedure Refresh;
procedure ApplyLayout;
```

C++Builder

```cpp
void __fastcall Refresh();
void __fastcall ApplyLayout();
```

| Methods | Description |
| --- | --- |
| `Refresh` | Rebuilds the diagram now. It raises EsgcDiagramError inside a transaction of the document. |
| `ApplyLayout` | Applies Layout to the current diagram as one undo step, written back with WriteBack. dgbNone does nothing. It raises EsgcDiagramError inside a transaction. |

## Method details

### Refresh

Rebuilds the diagram now. It raises EsgcDiagramError inside a transaction of the document.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### ApplyLayout

Applies Layout to the current diagram as one undo step, written back with WriteBack. dgbNone does nothing. It raises EsgcDiagramError inside a transaction.

```pascal
procedure ApplyLayout;
```

```cpp
void __fastcall ApplyLayout();
```

