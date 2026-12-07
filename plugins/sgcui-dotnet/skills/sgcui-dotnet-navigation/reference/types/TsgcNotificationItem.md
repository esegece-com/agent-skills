# TsgcNotificationItem

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `TsgcNotificationActions Actions { get; }` | [TsgcNotificationActions](TsgcNotificationActions.md) |
| `string ActorId { get; set; }` | `string` |
| `string Body { get; set; }` | `string` |
| `TsgcNotificationItems Collection { get; }` | [TsgcNotificationItems](TsgcNotificationItems.md) |
| `string Group { get; set; }` | `string` |
| `string Id { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `int Index { get; }` | `int` |
| `bool Read { get; set; }` | `bool` |
| `TsgcNotificationSeverity Severity { get; set; }` | [TsgcNotificationSeverity](TsgcNotificationSeverity.md) |
| `string Source { get; set; }` | `string` |
| `DateTime Time { get; set; }` | `DateTime` |
| `string Title { get; set; }` | `string` |
| `string Url { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcNotificationItem aSource)` | `void` |
| `DateTime LocalTime()` | `DateTime` |
| `TsgcNotificationModel Model()` | `TsgcNotificationModel` |
| `string ToString()` | `string` |

