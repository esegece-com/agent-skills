# TsgcWSUnknownAuthenticationEvent

kind: event handler type
unit: sgcServer_Indy_Base

A handler assigned to this event must match this signature:

```pascal
procedure(Connection: TsgcWSConnection; AuthType, AuthData: String; var aUser, aPassword: String; var Authenticated: Boolean) of object
```

