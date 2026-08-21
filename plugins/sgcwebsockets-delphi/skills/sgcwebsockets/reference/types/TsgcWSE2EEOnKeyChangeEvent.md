# TsgcWSE2EEOnKeyChangeEvent

kind: event handler type
unit: sgcWebSocket_Protocol_E2EE_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aUserId, aOldFingerprint, aNewFingerprint: string) of object
```

