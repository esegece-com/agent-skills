# TsgcGridSource_Items

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool AutoColumns { get; set; }` | `bool` |
| `string DataMember { get; set; }` | `string` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](TsgcGridData.md) |
| `object Items { get; set; }` | `object` |
| `string KeyMember { get; set; }` | `string` |
| `TsgcUIBindingList List { get; set; }` | [TsgcUIBindingList](TsgcUIBindingList.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `bool WriteBack { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `object ItemOfRow(int aViewRow)` | `object` |
| `void Load()` | `void` |
| `void Refresh()` | `void` |
| `int RowOfItem(object aItem)` | `int` |
| `bool SinkDeleteRow(string aKey, ref string aError)` | `bool` |
| `bool SinkInsertRow(ref string aKey, ref string aError)` | `bool` |
| `void SinkRowWritten(string aKey)` | `void` |
| `bool SinkWriteRow(string aKey, string[] aFields, object[] aValues, ref string aError)` | `bool` |

