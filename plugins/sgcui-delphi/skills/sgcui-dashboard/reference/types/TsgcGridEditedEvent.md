# TsgcGridEditedEvent

kind: event handler type
unit: sgcGrid_Data

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol: Integer; const aOldValue, aNewValue: Variant) of object
```

