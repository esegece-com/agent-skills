# TsgcSignHTTPRequestEvent

kind: event handler type
unit: sgcSign_WinHTTP

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aRequest: TsgcSignHTTPRequest; var aResponse: TsgcSignHTTPResponse; var aHandled: Boolean) of object
```

