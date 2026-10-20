# TsgcPivotBeforeFieldMoveEvent

kind: event handler type
unit: sgcPivotGrid_FieldList

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aFieldName: string; aFrom, aTo: TsgcPivotArea; var aAllow: Boolean) of object
```

