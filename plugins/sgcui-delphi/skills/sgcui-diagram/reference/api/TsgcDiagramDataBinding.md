# TsgcDiagramDataBinding

unit: sgcDiagram_Data

Add `sgcDiagram_Data` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) | `__property TsgcDiagramDocument * Document;` |
| `Table: IsgcUITable` | [IsgcUITable](../types/IsgcUITable.md) | `__property _di_IsgcUITable Table;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `ConnectorKind: TsgcDiagramConnectorKind` | [TsgcDiagramConnectorKind](../types/TsgcDiagramConnectorKind.md) | `__property TsgcDiagramConnectorKind ConnectorKind;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `Direction: TsgcDiagramDirection` | [TsgcDiagramDirection](../types/TsgcDiagramDirection.md) | `__property TsgcDiagramDirection Direction;` |
| `KeyField: string` | `string` | `__property UnicodeString KeyField;` |
| `LabelField: string` | `string` | `__property UnicodeString LabelField;` |
| `Layout: TsgcDiagramBindingLayout` | [TsgcDiagramBindingLayout](../types/TsgcDiagramBindingLayout.md) | `__property TsgcDiagramBindingLayout Layout;` |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` |
| `NodeHeight: Integer` | `Integer` | `__property int NodeHeight;` |
| `NodeShape: TsgcDiagramShape` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) | `__property TsgcDiagramShape NodeShape;` |
| `NodeWidth: Integer` | `Integer` | `__property int NodeWidth;` |
| `ParentField: string` | `string` | `__property UnicodeString ParentField;` |
| `ParentSeparator: string` | `string` | `__property UnicodeString ParentSeparator;` |
| `Target: TComponent` | `TComponent` | `__property TComponent * Target;` |
| `TreeStyle: TsgcDiagramTreeStyle` | [TsgcDiagramTreeStyle](../types/TsgcDiagramTreeStyle.md) | `__property TsgcDiagramTreeStyle TreeStyle;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCreateConnector: TsgcDiagramDataConnectorEvent` | [TsgcDiagramDataConnectorEvent](../types/TsgcDiagramDataConnectorEvent.md) | `__property TsgcDiagramDataConnectorEvent OnCreateConnector;` |
| `OnCreateNode: TsgcDiagramDataNodeEvent` | [TsgcDiagramDataNodeEvent](../types/TsgcDiagramDataNodeEvent.md) | `__property TsgcDiagramDataNodeEvent OnCreateNode;` |

## Methods

Delphi

```pascal
procedure Refresh;
```

C++Builder

```cpp
void __fastcall Refresh();
```

