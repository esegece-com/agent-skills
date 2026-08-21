# TsgcQUICDisconnectEvent

kind: event handler type
unit: sgcQUIC_Classes

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const Connection: TsgcQUICConnection; Code: Int64; const Reason: string) of object
```

