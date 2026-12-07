# TsgcDashboardActivityChanges

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcDashboardActivityChange this[int aIndex] { get; }` | `TsgcDashboardActivityChange` |
| `object Owner { get; }` | `object` |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDashboardActivityChange Add()` | `TsgcDashboardActivityChange` |
| `TsgcDashboardActivityChange Add(string aField, string aOldValue, string aNewValue)` | `TsgcDashboardActivityChange` |
| `void Assign(TsgcDashboardActivityChanges aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcDashboardActivityChange aItem)` | `int` |

