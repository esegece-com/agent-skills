# TsgcReportDesignOutlineNode

kind: class
unit: sgcReportDesign_Outline

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcReportDesignOutlineNodeKind (read-only)` | [TsgcReportDesignOutlineNodeKind](./TsgcReportDesignOutlineNodeKind.md) |
| `Caption: string (read-only)` | `string` |
| `Name: string (read-only)` | `string` |
| `SourceName: string (read-only)` | `string` |
| `Data: TObject (read-only)` | `TObject` |
| `ImageIndex: Integer (read-only)` | `Integer` |
| `Parent: TsgcReportDesignOutlineNode (read-only)` | [TsgcReportDesignOutlineNode](./TsgcReportDesignOutlineNode.md) |
| `Count: Integer (read-only)` | `Integer` |
| `Nodes[aIndex: Integer]: TsgcReportDesignOutlineNode (read-only)` | [TsgcReportDesignOutlineNode](./TsgcReportDesignOutlineNode.md) |

## Methods

```pascal
function Add(aKind: TsgcReportDesignOutlineNodeKind; const aCaption, aName: string; aData: TObject; aImageIndex: Integer) : TsgcReportDesignOutlineNode;
```

