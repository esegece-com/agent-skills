# TsgcHTTP3WebTransportSessionEvent

kind: event handler type
unit: sgcHTTP3_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aConnection: TsgcQUICServerConnection; const aSession: TsgcWebTransportSession; var aAccept: Boolean) of object
```

