# TsgcGridAlarmStateEvent

kind: event handler type
unit: sgcGrid_Alarm

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aAlarm: TsgcGridAlarm; aOldState, aNewState: TsgcGridAlarmState) of object
```

