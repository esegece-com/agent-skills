# TsgcReportDesignOutlineNode

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `string Caption { get; }` | `string` |
| `int Count { get; }` | `int` |
| `object Data { get; }` | `object` |
| `int ImageIndex { get; }` | `int` |
| `TsgcReportDesignOutlineNode this[int aIndex] { get; }` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `TsgcReportDesignOutlineNodeKind Kind { get; }` | `TsgcReportDesignOutlineNodeKind` |
| `string Name { get; }` | `string` |
| `TsgcReportDesignOutlineNode Parent { get; }` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `string SourceName { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportDesignOutlineNode Add(TsgcReportDesignOutlineNodeKind aKind, string aCaption, string aName, object aData, int aImageIndex)` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `TsgcReportDesignOutlineNode Nodes(int aIndex)` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |

