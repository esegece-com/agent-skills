# TsgcReportDesignOutline

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcReportDesignDocument Document { get; }` | [TsgcReportDesignDocument](TsgcReportDesignDocument.md) |
| `TsgcReportDesignOutlineNode this[int aIndex] { get; }` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `EventHandler OnRebuild { get; set; }` | `EventHandler` |
| `TsgcStringList Variables { get; set; }` | [TsgcStringList](TsgcStringList.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` |
| `void ClearDataSources()` | `void` |
| `void DocumentChange(object Sender, TsgcReportDesignChangeKind aKind, object aObject)` | `void` |
| `TsgcReportDesignOutlineNode FindNode(object aObject)` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `void GetSelectedNodes(List<TsgcReportDesignOutlineNode> aList)` | `void` |
| `void Rebuild()` | `void` |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |
| `TsgcReportDesignOutlineNode Roots(int aIndex)` | [TsgcReportDesignOutlineNode](TsgcReportDesignOutlineNode.md) |
| `bool SelectNode(TsgcReportDesignOutlineNode aNode, bool aAdd)` | `bool` |

