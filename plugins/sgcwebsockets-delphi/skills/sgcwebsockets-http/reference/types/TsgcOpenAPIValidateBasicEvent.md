# TsgcOpenAPIValidateBasicEvent

kind: event handler type
unit: sgcHTTP_OpenAPI_Server_Engine

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUser, aPassword: string; const aContext: TsgcOpenAPIServerContext; var Valid: Boolean) of object
```

