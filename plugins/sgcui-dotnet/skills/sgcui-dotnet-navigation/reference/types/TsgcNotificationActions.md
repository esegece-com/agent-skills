# TsgcNotificationActions

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcNotificationAction this[int aIndex] { get; set; }` | `TsgcNotificationAction` |
| `TsgcNotificationItem Owner { get; }` | [TsgcNotificationItem](TsgcNotificationItem.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNotificationAction Add()` | `TsgcNotificationAction` |
| `TsgcNotificationAction Add(string aId, string aCaption)` | `TsgcNotificationAction` |
| `void Assign(TsgcNotificationActions aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(string aId)` | `int` |

