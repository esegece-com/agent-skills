# TsgcGridServerWriteRowEvent

kind: event handler type
unit: sgcGrid_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aKey: string; const aFields: array of string; const aValues: array of Variant; var aError: string; var aResult: Boolean) of object
```

