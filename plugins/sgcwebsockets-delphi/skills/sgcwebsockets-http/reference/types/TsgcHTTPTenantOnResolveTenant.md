# TsgcHTTPTenantOnResolveTenant

kind: event handler type
unit: sgcHTTP_REST_Server_Tenancy

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aHost, aPath, aHeaderValue, aJWTPayload: string; var aTenant: string) of object
```

