# TsgcQUICClientStreamDataEvent

kind: event handler type
unit: sgcQUIC_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aStreamId: Int64; aUnidirectional: Boolean; const aData: TBytes) of object
```

