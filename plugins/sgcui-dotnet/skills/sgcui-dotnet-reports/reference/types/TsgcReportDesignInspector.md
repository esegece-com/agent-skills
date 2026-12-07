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
| `bool AddScriptProcedure(string aPath)` | `bool` |
| `void Build()` | `void` |
| `void ClearDataSources()` | `void` |
| `TsgcReportDataSource DataSources(int aIndex)` | [TsgcReportDataSource](TsgcReportDataSource.md) |
| `void DocumentChange(object Sender, TsgcReportDesignChangeKind aKind, object aObject)` | `void` |
| `void DocumentSelectionChange(object Sender, EventArgs e)` | `void` |
| `TsgcReportDesignProperty Find(string aPath)` | [TsgcReportDesignProperty](TsgcReportDesignProperty.md) |
| `bool GetHighlights(List<string> aConditions, List<string> aStyleNames)` | `bool` |
| `bool GetParameters(TsgcReportParameters aParameters)` | `bool` |
| `bool GetTable(TsgcReportTableOptions aTable)` | `bool` |
| `string NewScriptProcedureName(string aPath)` | `string` |
| `TsgcReportDesignProperty Properties(int aIndex)` | [TsgcReportDesignProperty](TsgcReportDesignProperty.md) |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |
| `int RemoveUnusedAutoStyles()` | `int` |
| `bool SetHighlights(List<string> aConditions, List<string> aStyleNames)` | `bool` |
| `bool SetParameters(TsgcReportParameters aParameters)` | `bool` |
| `bool SetReportScript(string aText)` | `bool` |
| `bool SetTable(TsgcReportTableOptions aTable)` | `bool` |
| `bool SetValue(string aPath, string aValue)` | `bool` |

