# TsgcWSSendBufferFullEvent

kind: event handler type
unit: sgcWebSocket_Classes

A handler assigned to this event must match this signature:

```pascal
procedure(Connection: TsgcWSConnection; const QueueSize: Integer; var DropMessage: Boolean) of object
```

