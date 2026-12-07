# TsgcToast

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `string Body { get; }` | `string` |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `bool Closing { get; }` | `bool` |
| `TsgcToastController Controller { get; }` | [TsgcToastController](TsgcToastController.md) |
| `int Duration { get; }` | `int` |
| `TsgcToastHit Hot { get; }` | [TsgcToastHit](TsgcToastHit.md) |
| `string Id { get; }` | `string` |
| `int ImageIndex { get; }` | `int` |
| `TsgcToastLayout Layout { get; }` | [TsgcToastLayout](TsgcToastLayout.md) |
| `TsgcNotificationItem Notification { get; }` | [TsgcNotificationItem](TsgcNotificationItem.md) |
| `string NotificationId { get; }` | `string` |
| `double Opacity { get; }` | `double` |
| `int Remaining { get; }` | `int` |
| `TsgcNotificationSeverity Severity { get; }` | [TsgcNotificationSeverity](TsgcNotificationSeverity.md) |
| `bool ShowClose { get; }` | `bool` |
| `bool Sticky { get; }` | `bool` |
| `long Tag { get; set; }` | `long` |
| `string Title { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string ActionCaption(int aIndex)` | `string` |
| `int ActionCount()` | `int` |
| `string ActionId(int aIndex)` | `string` |
| `void AssignLayout(TsgcToastLayout aLayout)` | `void` |
| `bool CountsDown()` | `bool` |

