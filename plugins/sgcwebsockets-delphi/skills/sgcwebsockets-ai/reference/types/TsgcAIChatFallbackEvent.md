# TsgcAIChatFallbackEvent

kind: event handler type
unit: sgcAI_Chat

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aFromProvider, aFromModel, aToProvider, aToModel, aError: string) of object
```

