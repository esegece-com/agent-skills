# TsgcNotificationModel

kind: class
unit: sgcNavigation_Notification

## Properties

| Delphi | Type |
| --- | --- |
| `Items: TsgcNotificationItems` | [TsgcNotificationItems](./TsgcNotificationItems.md) |
| `MaxCount: Integer` | `Integer` |
| `KeepDismissed: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnNotification: TsgcNotificationEvent` | [TsgcNotificationEvent](./TsgcNotificationEvent.md) |
| `OnUnreadCountChange: TNotifyEvent` | `TNotifyEvent` |
| `OnAction: TsgcNotificationActionEvent` | [TsgcNotificationActionEvent](./TsgcNotificationActionEvent.md) |
| `OnGetTime: TsgcNotificationGetTimeEvent` | [TsgcNotificationGetTimeEvent](./TsgcNotificationGetTimeEvent.md) |

## Methods

```pascal
procedure AddObserver(const aEvent: TsgcNotificationEvent);
procedure RemoveObserver(const aEvent: TsgcNotificationEvent);
function ObserverCount: Integer;
procedure BeginUpdate;
procedure EndUpdate;
function Add(const aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
function Post(const aId, aTitle, aBody: string; aSeverity: TsgcNotificationSeverity = nsvInfo; const aGroup: string = ''): TsgcNotificationItem;
function Find(const aId: string): TsgcNotificationItem;
function MarkRead(const aId: string): Boolean;
function MarkUnread(const aId: string): Boolean;
procedure MarkAllRead;
function Dismiss(const aId: string): Boolean;
function Restore(const aId: string): Boolean;
procedure Clear;
procedure ExecuteAction(aItem: TsgcNotificationItem; const aActionId: string);
function UnreadCount: Integer;
function UnreadCountOf(const aGroup: string): Integer;
function HighestUnreadSeverity(out aSeverity: TsgcNotificationSeverity): Boolean;
function SaveToJSON: string;
procedure LoadFromJSON(const aJSON: string);
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function ApplyMessage(const aJSON: string): Boolean;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Boolean;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
function BadgeCount: Integer;
procedure AddBadgeObserver(const aObserver: IsgcUIBadgeObserver);
procedure RemoveBadgeObserver(const aObserver: IsgcUIBadgeObserver);
```

