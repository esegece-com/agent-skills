# TsgcNotificationToggleEvent

kind: event handler type
unit: sgcNavigation_NotifyPrefs

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aCategory: string; aChannel: TsgcNotificationChannel; aValue: Boolean) of object
```

