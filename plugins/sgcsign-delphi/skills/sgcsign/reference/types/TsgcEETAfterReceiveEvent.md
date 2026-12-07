# TsgcEETAfterReceiveEvent

kind: event handler type
unit: sgcSign_EET_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aResponseXML, aTransactionId: string; aStatusCode: Integer) of object
```

