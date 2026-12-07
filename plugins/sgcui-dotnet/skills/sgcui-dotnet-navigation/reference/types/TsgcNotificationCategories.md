# TsgcNotificationCategories

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcNotificationCategory this[int aIndex] { get; set; }` | [TsgcNotificationCategory](TsgcNotificationCategory.md) |
| `TsgcNotificationPreferences Owner { get; }` | `TsgcNotificationPreferences` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNotificationCategory Add()` | [TsgcNotificationCategory](TsgcNotificationCategory.md) |
| `TsgcNotificationCategory Add(string aName, string aCaption)` | [TsgcNotificationCategory](TsgcNotificationCategory.md) |
| `void Assign(TsgcNotificationCategories aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcNotificationCategory Find(string aName)` | [TsgcNotificationCategory](TsgcNotificationCategory.md) |
| `int IndexOfName(string aName)` | `int` |

