# TsgcAI_MCP_Client_OnToolChangedEvent

kind: event handler type
unit: sgcAI_MCP_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aToolName, aOldHash, aNewHash: string; var aAccept: Boolean) of object
```

