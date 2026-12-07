# TsgcMailOAuth2DeviceCodeEvent

kind: event handler type
unit: sgcAuth_Mail_OAuth2

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const UserCode, VerificationURI, VerificationURIComplete: String; const ExpiresIn: Integer) of object
```

