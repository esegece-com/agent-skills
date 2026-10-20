# TsgcGridServerRowCountEvent

kind: event handler type
unit: sgcGrid_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aQuery: TsgcGridServerQuery; var aCount: Integer; var aExact: Boolean) of object
```

