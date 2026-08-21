# TsgcWSE2EEOnVerifyPeerIdentityEvent

kind: event handler type
unit: sgcWebSocket_Protocol_E2EE_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUserId, aIdentityPublicKey, aFingerprint: string; var aAccept: Boolean) of object
```

