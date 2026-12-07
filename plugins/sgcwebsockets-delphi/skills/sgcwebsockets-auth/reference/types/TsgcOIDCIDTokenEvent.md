# TsgcOIDCIDTokenEvent

kind: event handler type
unit: sgcAuth_OIDC_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aClaims: string; aValid: Boolean; const aError: string) of object
```

