# TsgcPropertyGridChangingEvent

kind: event handler type
unit: sgcEditors_PropertyGrid

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow: TsgcPropertyGridRow; var aValue: string; var aAllow: Boolean) of object
```

