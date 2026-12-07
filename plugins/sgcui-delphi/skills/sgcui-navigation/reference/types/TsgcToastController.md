# TsgcToastController

kind: class
unit: sgcNavigation_Toast

## Properties

| Delphi | Type |
| --- | --- |
| `Toasts[aIndex: Integer]: TsgcToast (read-only)` | [TsgcToast](./TsgcToast.md) |
| `Queued[aIndex: Integer]: TsgcToast (read-only)` | [TsgcToast](./TsgcToast.md) |
| `Paused: Boolean (read-only)` | `Boolean` |
| `TimerInterval: Integer (read-only)` | `Integer` |
| `Model: TsgcNotificationModel` | [TsgcNotificationModel](./TsgcNotificationModel.md) |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](./TsgcNotificationPreferences.md) |
| `Animate: Boolean` | `Boolean` |
| `AutoShow: Boolean` | `Boolean` |
| `Duration: Integer` | `Integer` |
| `Margin: Integer` | `Integer` |
| `MarkReadOnClick: Boolean` | `Boolean` |
| `MaxVisible: Integer` | `Integer` |
| `PauseOnHover: Boolean` | `Boolean` |
| `Position: TsgcToastPosition` | [TsgcToastPosition](./TsgcToastPosition.md) |
| `ShowClose: Boolean` | `Boolean` |
| `Spacing: Integer` | `Integer` |
| `StickySeverities: TsgcNotificationSeverities` | `TsgcNotificationSeverities` |
| `Width: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnToastShow: TsgcToastEvent` | [TsgcToastEvent](./TsgcToastEvent.md) |
| `OnToastClose: TsgcToastCloseEvent` | [TsgcToastCloseEvent](./TsgcToastCloseEvent.md) |
| `OnToastClick: TsgcToastEvent` | [TsgcToastEvent](./TsgcToastEvent.md) |
| `OnAction: TsgcToastActionEvent` | [TsgcToastActionEvent](./TsgcToastActionEvent.md) |

## Methods

```pascal
function Show(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; aDuration: Integer = -1; aImageIndex: Integer = -1): TsgcToast;
function ShowNotification(aItem: TsgcNotificationItem): TsgcToast;
procedure Close(aToast: TsgcToast; aReason: TsgcToastCloseReason = tcrCode);
procedure CloseAll;
procedure Tick(aNowMs: Cardinal);
procedure PointerMove(aToast: TsgcToast; X, Y: Integer);
procedure PointerLeave(aToast: TsgcToast);
procedure Click(aToast: TsgcToast; X, Y: Integer);
procedure ExecuteAction(aToast: TsgcToast; aIndex: Integer);
function HitTest(aToast: TsgcToast; X, Y: Integer): TsgcToastHit;
procedure Layout;
function Count: Integer;
function QueueCount: Integer;
function FindByNotification(const aId: string): TsgcToast;
```

