# TsgcHTTP3PushEvent

kind: event handler type
unit: sgcHTTP3_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; aPushId: Int64; const aResponse: TsgcHTTP3Response) of object
```

