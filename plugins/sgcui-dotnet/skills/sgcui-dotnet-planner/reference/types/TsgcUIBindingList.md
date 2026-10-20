# TsgcUIBindingList

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool AutoMembers { get; set; }` | `bool` |
| `bool CanAddNew { get; }` | `bool` |
| `bool CanRemove { get; }` | `bool` |
| `int Count { get; }` | `int` |
| `string DataMember { get; set; }` | `string` |
| `Type ItemType { get; }` | `Type` |
| `string KeyMember { get; set; }` | `string` |
| `int MaxBatch { get; set; }` | `int` |
| `IList<string> Members { get; }` | `IList<string>` |
| `TsgcUIBindingChangedEvent OnChanged { get; set; }` | `TsgcUIBindingChangedEvent` |
| `object Source { get; set; }` | `object` |
| `int Throttle { get; set; }` | `int` |
| `bool TrackItems { get; set; }` | `bool` |
| `uint Version { get; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIMemberAccessor Accessor(string aPath)` | `TsgcUIMemberAccessor` |
| `TsgcUIMemberAccessor Accessor(int aCol)` | `TsgcUIMemberAccessor` |
| `object AddNew(out string aError)` | `object` |
| `void Dispose()` | `void` |
| `object GetValue(int aIndex, string aPath)` | `object` |
| `int IndexOf(object aItem)` | `int` |
| `int IndexOfKey(string aKey)` | `int` |
| `object Item(int aIndex)` | `object` |
| `string KeyOf(int aIndex)` | `string` |
| `void Refresh()` | `void` |
| `bool RemoveAt(int aIndex, out string aError)` | `bool` |
| `bool SetValue(int aIndex, string aPath, object aValue, out string aError)` | `bool` |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableColCount()` | `int` |
| `string TableColName(int aCol)` | `string` |
| `void TableLock()` | `void` |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` |
| `int TableRowCount()` | `int` |
| `string TableText(int aRow, int aCol)` | `string` |
| `void TableUnlock()` | `void` |
| `object TableValue(int aRow, int aCol)` | `object` |
| `uint TableVersion()` | `uint` |

