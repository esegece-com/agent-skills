# TsgcHTTPGatewayErrorEvent

kind: event handler type
unit: sgcHTTP_Gateway

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; Handler: TsgcHTTPGatewayHandler; ARequestInfo: TIdHTTPRequestInfo; StatusCode: Integer; const Error: string) of object
```

