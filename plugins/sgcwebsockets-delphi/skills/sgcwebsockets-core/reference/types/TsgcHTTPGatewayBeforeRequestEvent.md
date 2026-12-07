# TsgcHTTPGatewayBeforeRequestEvent

kind: event handler type
unit: sgcHTTP_Gateway

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; Handler: TsgcHTTPGatewayHandler; ARequestInfo: TIdHTTPRequestInfo; const Environment: TStrings) of object
```

