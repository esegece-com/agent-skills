# TsgcAIVoiceAgentToolCallEvent

kind: event handler type
unit: sgcAI_VoiceAgent_Types

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aCallId, aName, aArguments: string; var aResult: string; var aHandled: Boolean) of object
```

