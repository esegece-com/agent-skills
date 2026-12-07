# TsgcMailOAuth2TokensEvent

kind: event handler type
unit: sgcAuth_Mail_OAuth2

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const AccessToken, RefreshToken: String; const ExpiresAt: TDateTime) of object
```

