# TsgcWebAuthnOnAuthenticationGetCredential

kind: event handler type
unit: sgcWebAuthn_Server

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aCredentialId: string; const aCredentialRecord: TsgcWebAuthn_CredentialRecord; var Found: Boolean) of object
```

