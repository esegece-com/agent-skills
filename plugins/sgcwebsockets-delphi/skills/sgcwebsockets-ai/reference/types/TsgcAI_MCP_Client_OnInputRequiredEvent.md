# TsgcAI_MCP_Client_OnInputRequiredEvent

kind: event handler type
unit: sgcAI_MCP_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aMethod: string; const aInputRequests: TsgcAI_MCP_Client_InputRequests; var Accept: Boolean) of object
```

