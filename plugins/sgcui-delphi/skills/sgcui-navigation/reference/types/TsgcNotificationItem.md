# TsgcNotificationItem

kind: class
unit: sgcNavigation_Notification

## Properties

| Delphi | Type |
| --- | --- |
| `Id: string` | `string` |
| `Title: string` | `string` |
| `Body: string` | `string` |
| `Severity: TsgcNotificationSeverity` | [TsgcNotificationSeverity](./TsgcNotificationSeverity.md) |
| `Time: TDateTime` | `TDateTime` |
| `Read: Boolean` | `Boolean` |
| `Dismissed: Boolean` | `Boolean` |
| `CanDismiss: Boolean` | `Boolean` |
| `Group: string` | `string` |
| `Source: string` | `string` |
| `ActorId: string` | `string` |
| `Url: string` | `string` |
| `ImageIndex: Integer` | `Integer` |
| `Actions: TsgcNotificationActions` | [TsgcNotificationActions](./TsgcNotificationActions.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function LocalTime: TDateTime;
```

