# TsgcGridDetailOptions

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcGridColumns Columns { get; set; }` | [TsgcGridColumns](TsgcGridColumns.md) |
| `string DetailKeyField { get; set; }` | `string` |
| `int Lines { get; set; }` | `int` |
| `string MasterKeyField { get; set; }` | `string` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `object Source { get; set; }` | `object` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcGridDetailOptions aSource)` | `void` |
| `TsgcGridData SourceData()` | [TsgcGridData](TsgcGridData.md) |

