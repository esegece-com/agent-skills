# TsgcDashboardFilter

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcDashboardFilterCondition this[int Index] { get; }` | `TsgcDashboardFilterCondition` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDashboardFilterChangingEvent OnChanging { get; set; }` | `TsgcDashboardFilterChangingEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `bool Matches(IsgcUITable aTable, int aRow, object aSkipTile)` | `bool` |
| `void Remove(string aField)` | `void` |
| `void SetValue(object aTile, string aField, object aValue)` | `void` |

