# TsgcAIAgentToolCallEvent

kind: event handler type
unit: sgcAI_Agent

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aToolName, aArguments: string; var aResult: string; var aHandled: Boolean) of object
```

