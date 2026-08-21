# TsgcHTTP3RequestEvent

kind: event handler type
unit: sgcHTTP3_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aConnection: TsgcQUICServerConnection; const aRequest: TsgcHTTP3Request; const aResponse: TsgcHTTP3Response) of object
```

