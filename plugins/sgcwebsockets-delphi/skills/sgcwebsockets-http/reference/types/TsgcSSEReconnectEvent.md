# TsgcSSEReconnectEvent

kind: event handler type
unit: sgcHTTP_SSE_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aAttempt: Integer; var aDelay: Integer; var aCancel: Boolean) of object
```

