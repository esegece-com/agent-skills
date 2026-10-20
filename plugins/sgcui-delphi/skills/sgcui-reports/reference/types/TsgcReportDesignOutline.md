# TsgcReportDesignOutline

kind: class
unit: sgcReportDesign_Outline

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcReportDesignDocument (read-only)` | [TsgcReportDesignDocument](./TsgcReportDesignDocument.md) |
| `Count: Integer (read-only)` | `Integer` |
| `Roots[aIndex: Integer]: TsgcReportDesignOutlineNode (read-only)` | [TsgcReportDesignOutlineNode](./TsgcReportDesignOutlineNode.md) |
| `Variables: TStrings` | `TStrings` |

## Events

| Delphi | Type |
| --- | --- |
| `OnRebuild: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Rebuild;
function FindNode(aObject: TObject): TsgcReportDesignOutlineNode;
function SelectNode(aNode: TsgcReportDesignOutlineNode; aAdd: Boolean = False): Boolean;
procedure GetSelectedNodes(aList: TList);
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure ClearDataSources;
procedure DocumentChange(Sender: TObject; aKind: TsgcReportDesignChangeKind; aObject: TObject);
```

