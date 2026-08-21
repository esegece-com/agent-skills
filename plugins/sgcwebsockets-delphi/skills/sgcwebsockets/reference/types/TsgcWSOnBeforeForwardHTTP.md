# TsgcWSOnBeforeForwardHTTP

kind: event handler type
unit: sgcHTTP_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Connection: TsgcWSConnection; ARequestInfo: TIdHTTPRequestInfo; aForward: TsgcWSServerForwardHTTP) of object
```

