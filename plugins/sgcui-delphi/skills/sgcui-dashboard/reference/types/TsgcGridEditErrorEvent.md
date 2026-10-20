# TsgcGridEditErrorEvent

kind: event handler type
unit: sgcGrid_Data

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aRow, aCol: Integer; const aText: string; var aMessage: string) of object
```

