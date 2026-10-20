# TsgcGridDetailSet

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcGridData Master { get; }` | [TsgcGridData](TsgcGridData.md) |
| `TsgcGridGetDetailDataEvent OnGetDetailData { get; set; }` | [TsgcGridGetDetailDataEvent](TsgcGridGetDetailDataEvent.md) |
| `TsgcUINotifyEvent OnSourceChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcGridDetailOptions Options { get; }` | [TsgcGridDetailOptions](TsgcGridDetailOptions.md) |
| `TsgcGridData SourceData { get; }` | [TsgcGridData](TsgcGridData.md) |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Active()` | `bool` |
| `void CollapseAll()` | `void` |
| `int Count()` | `int` |
| `void Dispose()` | `void` |
| `bool Expanded(int aRow)` | `bool` |
| `bool ExpandedByKey(string aKey)` | `bool` |
| `string MasterKey(int aRow)` | `string` |
| `void Refresh()` | `void` |
| `void SetExpanded(int aRow, bool aExpanded)` | `void` |
| `void SetExpandedByKey(string aKey, bool aExpanded)` | `void` |
| `void Update()` | `void` |
| `TsgcGridDetailView View(int aRow)` | [TsgcGridDetailView](TsgcGridDetailView.md) |
| `TsgcGridDetailView ViewByKey(string aKey)` | [TsgcGridDetailView](TsgcGridDetailView.md) |
| `TsgcGridDetailView Views(int aIndex)` | [TsgcGridDetailView](TsgcGridDetailView.md) |

