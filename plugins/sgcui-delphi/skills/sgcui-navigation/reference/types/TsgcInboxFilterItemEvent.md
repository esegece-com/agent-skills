# TsgcInboxFilterItemEvent

kind: event handler type
unit: sgcNavigation_Inbox

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aTab: TsgcInboxTab; aItem: TsgcNotificationItem; var aAccept: Boolean) of object
```

