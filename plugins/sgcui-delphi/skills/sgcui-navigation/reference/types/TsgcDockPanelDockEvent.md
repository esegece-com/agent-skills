# TsgcDockPanelDockEvent

kind: event handler type
unit: sgcNavigation_Dock

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel; var aAllow: Boolean) of object
```

