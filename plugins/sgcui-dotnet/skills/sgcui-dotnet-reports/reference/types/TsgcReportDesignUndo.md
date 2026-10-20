# TsgcReportDesignUndo

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `bool InTransaction { get; }` | `bool` |
| `int Limit { get; set; }` | `int` |
| `long MaxBytes { get; set; }` | `long` |
| `long PoolBytes { get; }` | `long` |
| `int PoolCount { get; }` | `int` |
| `int RedoCount { get; }` | `int` |
| `TsgcReport Report { get; }` | `TsgcReport` |
| `bool Restoring { get; }` | `bool` |
| `int UndoCount { get; }` | `int` |
| `long UsedBytes { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginTransaction(string aCaption, List<string> aSelection)` | `void` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void ChangedOutside()` | `void` |
| `void Clear()` | `void` |
| `bool EndTransaction(List<string> aSelection)` | `bool` |
| `string Expand(string aSnapshot)` | `string` |
| `bool Redo(List<string> aSelection)` | `bool` |
| `string RedoCaption()` | `string` |
| `void Restore(string aSnapshot)` | `void` |
| `string Snapshot()` | `string` |
| `bool Undo(List<string> aSelection)` | `bool` |
| `string UndoCaption()` | `string` |

