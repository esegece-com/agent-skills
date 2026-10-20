# TsgcReportDesignInspector

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `int DataSourceCount { get; }` | `int` |
| `TsgcReportDesignDocument Document { get; }` | [TsgcReportDesignDocument](TsgcReportDesignDocument.md) |
| `TsgcReportDesignProperty this[int aIndex] { get; }` | [TsgcReportDesignProperty](TsgcReportDesignProperty.md) |
| `string LastError { get; }` | `string` |
| `EventHandler OnChanged { get; set; }` | `EventHandler` |
| `string PageName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` |
| `void Build()` | `void` |
| `void ClearDataSources()` | `void` |
| `TsgcReportDataSource DataSources(int aIndex)` | [TsgcReportDataSource](TsgcReportDataSource.md) |
| `void DocumentChange(object Sender, TsgcReportDesignChangeKind aKind, object aObject)` | `void` |
| `void DocumentSelectionChange(object Sender, EventArgs e)` | `void` |
| `TsgcReportDesignProperty Find(string aPath)` | [TsgcReportDesignProperty](TsgcReportDesignProperty.md) |
| `TsgcReportDesignProperty Properties(int aIndex)` | [TsgcReportDesignProperty](TsgcReportDesignProperty.md) |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |
| `int RemoveUnusedAutoStyles()` | `int` |
| `bool SetValue(string aPath, string aValue)` | `bool` |

