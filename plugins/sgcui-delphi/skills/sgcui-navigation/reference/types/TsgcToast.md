# TsgcToast

kind: class
unit: sgcNavigation_Toast

## Properties

| Delphi | Type |
| --- | --- |
| `ActionCaption[aIndex: Integer]: string (read-only)` | `string` |
| `ActionId[aIndex: Integer]: string (read-only)` | `string` |
| `Body: string (read-only)` | `string` |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Closing: Boolean (read-only)` | `Boolean` |
| `Controller: TsgcToastController (read-only)` | [TsgcToastController](./TsgcToastController.md) |
| `Duration: Integer (read-only)` | `Integer` |
| `Hot: TsgcToastHit (read-only)` | [TsgcToastHit](./TsgcToastHit.md) |
| `Id: string (read-only)` | `string` |
| `ImageIndex: Integer (read-only)` | `Integer` |
| `Layout: TsgcToastLayout (read-only)` | [TsgcToastLayout](./TsgcToastLayout.md) |
| `Notification: TsgcNotificationItem (read-only)` | [TsgcNotificationItem](./TsgcNotificationItem.md) |
| `NotificationId: string (read-only)` | `string` |
| `Opacity: Double (read-only)` | `Double` |
| `Remaining: Integer (read-only)` | `Integer` |
| `Severity: TsgcNotificationSeverity (read-only)` | [TsgcNotificationSeverity](./TsgcNotificationSeverity.md) |
| `ShowClose: Boolean (read-only)` | `Boolean` |
| `Sticky: Boolean (read-only)` | `Boolean` |
| `Tag: TsgcNavigationTag` | `TsgcNavigationTag` |
| `Title: string (read-only)` | `string` |

## Methods

```pascal
function ActionCount: Integer;
procedure AssignLayout(const aLayout: TsgcToastLayout);
function CountsDown: Boolean;
```

